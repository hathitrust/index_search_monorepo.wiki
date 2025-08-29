## RabbitMQ official website: [Installing RabbitMQ | RabbitMQ](https://www.rabbitmq.com/docs/download) 

# Initial requirements and decisions

**1. We dockerize the application**
`docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management`

2. First iteration, we will use the **pattern RPC (Remote Procedure Call)**

3. Python client: Python client recommended by the RabbitMQ team: **Pika 1.3.2**

4. Protocol for messaging: **AMQP 0.9.1** 

### Initial requirements
- A **QueueProducer** and a **QueueConsumer** class need:

- One TCP connection per process accessing the queue.

- 1 or * channels 

-  a queue_setup (exchanges, binds, dead-letter queue)

- QueueProducer → _publish_messages()_

- QueueConsumer → _consume_messages()_

- Both classes should reuse the logic to:

  - Create the queue infrastructure

  - Check if the queue _is_ready()_

  - Reconnect if something went wrong 

  - The **queue_setup** consists of receiving parameters to create the queue, the exchanges, and the dead-letter queue. 

- Create a YAML file with the queue set up for QueueConsumer and QueueProducer. 

- Create a class to transform a YAML file into the attributes to initialize the queue. 

- Create a class **ChannelCreator** to manage channels and connections. [Jira Ticket](https://hathitrust.atlassian.net/jira/software/c/projects/ETT/boards/242?selectedIssue=ETT-125)

- QueueProducer will have one TCP/IP connection and create several channels using the same connection. It will have the queue_setup and the
queue parameters.

- When _queue_producer_ is initialized - _init()_ method - we check if the queue was created, if created, ok, otherwise create_queue_setup.

- Before publishing a document, we will check if a channel exists; if it exists, then publish; otherwise, a new channel should be created. 

- We will use the _queue_reconnect()_ method to ensure a new channel is created and this channel is updated on the queue_producer instance.

# HT_Indexer - queue message Class diagram

![ht-indexer queue classes diagram](https://github.com/hathitrust/index_search_monorepo/blob/ETT-125-queue_config_parameters/app/ht_indexer/documentation/queue_classes_diagram.jpg)

**Miro board**: https://miro.com/app/board/uXjVM1-Swlw=/?moveToWidget=3458764638694661999&cot=14Connect your Miro account 

**ChannelCreator**

- Maintains a single TCP/IP connection to RabbitMQ.

- Provides a method _get_channel()_ to create new channels (thread-safe).

- Used by both _QueueProducer_ and _QueueConsumer_.

**Next step**: Implement a mechanism to create thread-safe channels to use in the retriever_service multi-threaded environment

**QueueManager**

- Reusable logic to:

 - _set_up_queue()_ – declare queue, exchange, bindings.
 
 - _is_ready()_ – check if queue exists with expected settings.

 - Set up a dead-letter queue (It would be optional, but right now every time a queue is created, it is created with its dead-letter-queue)

 - It does not handle channels.

 - Used by both producer and consumer (composition).

**QueueConfig**

- Reads a YAML config file.

- Parses queue parameters (e.g., queue name, exchange name, DLQ name, durable, etc.).

- Returns a dict or a QueueSettings dataclass used to initialize QueueManager.

**QueueProducer**

- Owns: 1) a ChannelCreator, 2) a current channel, 3) a QueueManager

- On __init__()_ it initializes the queue setup and uses is_ready() to check if the queue already existed.

- On publish_messages() checks if the channel is open, if not, it calls the _queue_reconnect()_.

- _queue_reconnect()_  it recreates the channel and associates the new channel with the producer instance.

**QueueConsumer**

- Similar to QueueProducer, but with the _consume_messages()_ method.

**Note**: May set up a separate channel for DLQ if needed. (Something to check when we implement the logic that consume messages from the dead-letter queue)

# HT-indexer queue architecture

In RabbitMQ a message can never be sent directly to the queue; it always needs to go through an exchange.

It's a good practice to repeat declaring the queue in both the producer and the consumer. We always check if the queue exists.

Our exchange type is **Direct**: it means – the exchange forwards the message to a queue whose binding key exactly matches the routing key of the message

**Exchange**: Receives messages from the producer and pushes them to the queues. It knows what to do with any message. The exchange knows the queue to route a message using the parameter routing_key defined by the producer and consumer instances.  

`ht_channel.exchange_declare(self.exchange, `
`durable=True, `
`exchange_type="direct", `
`auto_delete=False)`

The parameter _auto_delete=False_ specifies that any messages are not deleted from the queue.

**Channel**: durable=True => We declare our queue as durable to make sure the queue will survive a RabbitMQ node restart

**Bindings**: It is a relationship between an exchange and a queue (the queue is interested in messages from this exchange). The routing key must match the binding exactly.


`ht_channel.queue_bind(self.queue_name, `
`self.exchange, `
`routing_key=self.queue_name)`

**Queue connection**:

We use _pika.BlockingConnection_ to interact with RabbitMQ. Every call waits until it’s completed before moving to the next one.

_start_consuming()_ will block the thread until messages arrive or the process is interrupted.

**Messages**: Our messages are durable: mark our messages as persistent - by supplying a _delivery_mode_ property with the value of 2

**Consumer**: In our logic we support [message acknowledgments](https://www.rabbitmq.com/docs/confirms). An ack(nowledgement) is sent back by the consumer to tell RabbitMQ that a particular message has been received, processed, and that RabbitMQ is free to delete it.

If a consumer dies (its channel is closed, the TCP connection could be alive) without sending an ack, RabbitMQ will understand that a message wasn't processed fully and will re-queue it. If there are other consumers online at the same time, it will then quickly redeliver it to another consumer. That way, you can be sure that no message is lost, even if the workers occasionally die.

A timeout (30 minutes by default) is enforced on consumer delivery acknowledgement. This helps detect buggy (stuck) consumers that never acknowledge deliveries. 

**channel.basic_qos(prefetch_count=N)**: uses basic_qos protocol to tell RabbitMQ not to give more than N messages to a worker at a time. Or, in other words, don't dispatch a new message to a worker until it has processed and acknowledged the previous one

**producer**: Producer sends messages to an exchange. It does not even know if a message will be delivered to any queue at all. To ensure the message was delivered, we should define channel.confirm_delivery() on our channel. This operation slows down the publisher of messages because RabbitMQ confirms the message after load into the IO. On our implementation, the producer does not all.

# Queue behavior

### When you publish a message using **pika.BlockingConnection**, the message is buffered in memory until either: 

- The connection is flushed via producer.close(), or

- A publisher confirmation is received (if using confirm mode)

Until that happens, **the message hasn’t been fully handed over to RabbitMQ**. When we call _producer.close()_ we are doing more than closing a socket:

- The BlockingConnection flushes all outstanding messages.

- Ensures that any buffered messages are actually delivered to RabbitMQ before disconnecting.

Only after that, RabbitMQ considers the message officially received and makes it visible in the queue.

### Why get_total_messages() shows 0 before close?

If you're calling **get_total_messages()** right after publishing, but before closing the connection, you’re checking the queue before RabbitMQ has finalized the delivery.

Hence, the queue appears empty because RabbitMQ hasn’t committed the message yet.

### Should we create independent channels for the main queue and the dead-letter queue?

In RabbitMQ, you can have multiple channels per connection, and each channel is independent.

You can declare and consume both the main queue and the dead-letter queue using the same channel, and it works fine.

Alternatively, you might choose to use separate channels if you want to separate responsibilities (e.g., one thread consumes from the main queue, another from the DLQ).

In our implementation, we will have independent channels for the main and the dead-letter queue to isolate errors and create consumers (reprocess) that consume messages from the dead-letter queue.

### What happened when we purge the queue?

With _BlockingConnection_, RabbitMQ removes all messages in that queue immediately, and the call blocks until the server acknowledges the purge.

The queue is not deleted, just clears its contents. If a consumer is actively consuming messages, those messages may be purged before they are delivered.
_queue_purge_ only deletes **ready (not yet delivered) messages**. **Unacked** messages are considered in use and are not affected. For that reason, the queue_purge method in RabbitMQ sometimes appears not to clean up the queue.

### What is the redelivery_account?

RabbitMQ doesn’t expose a direct _redelivery_count_, but when a message is delivered again (e.g., due to rejection with _requeue=True_ or consumer crash), the _basic.deliver_ frame includes a redelivered flag (True or False). To track how many times a message has been redelivered, you'd have to implement this yourself (I have implemented it on the tests _test_queue_requeue_message_requeue_true_ and _test_queue_requeue_message_requeue_false_) . 

When we implement the logic to reprocess failed messages, we could add a header _x-redelivery-count _to each message any time the message is requeued. 

When a message is dead-lettered (e.g., due to _requeue=False_, it is not redelivered to the original consumer. It's treated as a new message routed to the DLQ, so:

 - The redelivered flag may be False in the DLQ

 - The DLQ does not receive a copy with increased redelivery count

 - The redelivery_count is not incremented automatically

### When a messages is in the queue. They have 2 different status:

- Ready: when it is waiting to be processed.

- Unacked: while the consumer is working on the message

Process: When a consumer connects to the queue it gets a batch of messages to process. The amount is given in the prefetch size. While this consumer is working on the messages they get the status unacked.

### basic.consume vs basic.get

In RabbitMQ documentation, say that basic.get request is expensive, however in my tests basic.get is faster that basic.consume. If you have to process message one by one it is obvious that basic.consume should be used.

### Good practice:

- Acknowledged or rejected all messages before purging.

- At the start and/or end of the test, purge the test-specific queue

- To keep tests isolated from each other.

 - To prevent leftover messages from affecting future tests.

 - To ensure each test starts with a clean state.

## References and tutorials

* [A pure python AMQP 0.9.1 library for connecting to the broker](https://pika.readthedocs.io/en/stable/)

* [RabbitMQ tutorial - "Hello world!" | RabbitMQ](https://www.rabbitmq.com/tutorials/tutorial-one-python)

* General: [Task Queues](https://www.fullstackpython.com/task-queues.html) 

* [RabbitMQ main site](https://www.rabbitmq.com/docs/download)

* [How to use RabbitMQ with Python?](https://medium.com/analytics-vidhya/how-to-use-rabbitmq-with-python-e0ccfe7fa959)

* Use [Pika documentation](https://pika.readthedocs.io/en/stable/index.html) to understand each of the pika functionalities used in our implementation.

* Use this [tutorial](https://www.rabbitmq.com/tutorials) to see different ways to communicate with RabbitMQ in different languages. 

* Documentation about Consumer Acknowledgements: [Consumer Acknowledgements and Publisher Confirms | RabbitMQ](https://www.rabbitmq.com/docs/confirms) 

* Discussion to interrupt the start_consuming thread: [interrupt thread with start_consuming method of pika](https://stackoverflow.com/questions/32220057/interrupt-thread-with-start-consuming-method-of-pika) 

* [How to Run Benchmarks | RabbitMQ](https://www.rabbitmq.com/blog/2020/06/04/how-to-run-benchmarks#some-common-impacts-on-performance)

### Different RabbitMQ implementations: 

* [RabbitMQ Tutorials | RabbitMQ](https://www.rabbitmq.com/tutorials) 

* [Using the Blocking Connection with connection recovery with multiple hosts — pika 1.3.2 documentation](https://pika.readthedocs.io/en/stable/examples/blocking_consume_recover_multiple_hosts.html) 

* Interesting implementation of Consumer Acknowledgements: [How to requeue the messages when the spider has error with scrapy and Rabbitmq (pika)](https://stackoverflow.com/questions/66380032/how-to-requeue-the-messages-when-the-spider-has-error-with-scrapy-and-rabbitmq) 

* [pika/examples/blocking_consume_recover_multiple_hosts.py at main · pika/pika](https://github.com/pika/pika/blob/main/examples/blocking_consume_recover_multiple_hosts.py) 

### Example of strategies to use RabbitMQ to temporarily move messages into the queue and retrieve later 

* [Re-Enqueuing with Delay in RabbitMQ with Pika](https://deepakjoseph08.medium.com/re-enqueuing-with-delay-in-rabbitmq-with-pika-d30797056468) 

* How to create a delayed queue in RabbitMQ?](https://stackoverflow.com/questions/17014584/how-to-create-a-delayed-queue-in-rabbitmq) 

### Dead letter exchanges explanation

 * [FAQ: When and how to use the RabbitMQ Dead Letter Exchange - CloudAMQP](https://www.cloudamqp.com/blog/when-and-how-to-use-the-rabbitmq-dead-letter-exchange.html) 

 * https://www.rabbitmq.com/docs/dlx#overview

### basic.consume vs basic.get
* [FAQ: RabbitMQ Basic Consumer vs. RabbitMQ Basic Get - CloudAMQP](https://www.cloudamqp.com/blog/rabbitmq-basic-consume-vs-rabbitmq-basic-get.html) 

* [How to get/know a message that is processing in RabbitMQ?](https://stackoverflow.com/questions/40027517/how-to-get-know-a-message-that-is-processing-in-rabbitmq) 

* [RabbitMQ Consume Messages in Batches and Ack them all at once](https://stackoverflow.com/questions/72315840/rabbitmq-consume-messages-in-batches-and-ack-them-all-at-once) 

* [RabbitMQ" What are "Ready" and "Unacked" types of messages?](https://stackoverflow.com/questions/31915773/rabbitmq-what-are-ready-and-unacked-types-of-messages) 

* [Are there disadvantages of using channel.Get() over channel.Consume()?](https://stackoverflow.com/questions/17163252/are-there-disadvantages-of-using-channel-get-over-channel-consume) 


### Python-focused client libraries
* [Code Design: resend a message to Rabbit from try except block](https://stackoverflow.com/questions/17864616/code-design-resend-a-message-to-rabbit-from-try-except-block) 

* [How to run RabbitMQ with Python - CloudAMQP](https://www.cloudamqp.com/blog/how-to-run-rabbitmq-with-python.html) 

* [Python and RabbitMQ - Best way to listen to consume events from multiple channels?](https://stackoverflow.com/questions/28550140/python-and-rabbitmq-best-way-to-listen-to-consume-events-from-multiple-channel) 

### Use some asynchronous framework:

* Example using tornado [An asynchronous RabbitMQ client in Python](https://fenga.medium.com/an-asynchronous-rabbitmq-client-in-python-274a310858a1) 

 - Note: This approach will allow for consuming for more queues and using less

* [aio-pika: ](https://aio-pika.readthedocs.io/en/latest/)A pure python AMQP 0.9.1 library making use of the asyncio framework

* [Qpid proton: ](https://qpid.apache.org/proton/)A Python library that allows you to use AMQP 1.0

Note: In [this](https://github.com/hathitrust/feed/blob/main/lib/HTFeed/Queue.pm) implementation, it seems blocking connection is used because mysql tables are updated with the status of the documents in the queue 

### Other alternative to connect to RabbitMQ 

 - An asyncio connection

 - SelectConnection (Using a callback function)
* To create a consumer in either the SelectConnection or AsyncioConnection set the [prefetch count ](https://www.cloudamqp.com/blog/how-to-optimize-the-rabbitmq-prefetch-count.html)and move from using basic_publish to basic_consume after binding to your queue in queue_bind_callback :



