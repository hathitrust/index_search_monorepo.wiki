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

- QueueConsumer → 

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

![alt](url)image-20250828-201511.png
Miro board: https://miro.com/app/board/uXjVM1-Swlw=/?moveToWidget=3458764638694661999&cot=14Connect your Miro account 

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

- Owns:

 - a ChannelCreator
 - a current channel
 - a QueueManager
 - On ___init__()_:
  
  - Initializes queue setup.
  
  - Uses is_ready() → if not, calls set_up_queue().

  - publish_messages():

Checks if channel is open.

If not → queue_reconnect().

queue_reconnect() 

recreate the channel 

Associate the new channel with the producer instance

QueueConsumer
Similar to QueueProducer, but with:

consume_messages() method.

May set up a separate channel for DLQ if needed. (Something to check when we implement the logic that consume messages from the dead-letter queue)

Same init logic via QueueManager.

ht_indexer queue architecture
In RabbitMQ a message can never be sent directly to the queue, it always needs to go through an exchange.

It's a good practice to repeat declaring the queue in both producer and queue. We always check if the queue exist.

our exchange type is Direct: it means – the exchange forwards the message to a queue whose binding key exactly matches the routing key of the message

Exchange

Receives messages from the producer and pushes them to the queues. It knows what to do with any message. 

The exchange knows the queue to route a message using the parameter routing_key defined by the producer and consumer instances.  



ht_channel.exchange_declare(self.exchange, 
durable=True, 
exchange_type="direct", 
auto_delete=False)
The exchange know what to do with the message, so the parameter auto_delete=False specify that any messages are not deleted from the queue.

Channel

durable=True => We declare our queue as durable to make sure the queue will survive a RabbitMQ node restart

Bindings:

It is a relationship between an exchange and a queue (the queue is interested in messages from this exchange)

The routing key must match binding exactly.



ht_channel.queue_bind(self.queue_name, 
self.exchange, 
routing_key=self.queue_name)
Queue connection:

We use pika.BlockingConnection to interact with RabbitMQ

Every call wait until it’s completed before moving to the next one.

start_consuming() will block the thread until messages arrive or the process is interrupted.

Messages definition
Our message are durable: mark our messages as persistent - by supplying a delivery_mode property with the value of 2

Consumer
In or logic we support [message acknowledgments](https://www.rabbitmq.com/docs/confirms). An ack(nowledgement) is sent back by the consumer to tell RabbitMQ that a particular message had been received, processed and that RabbitMQ is free to delete it.

If a consumer dies (its channel is closed, the TCP connection could be alive) without sending an ack, RabbitMQ will understand that a message wasn't processed fully and will re-queue it. If there are other consumers online at the same time, it will then quickly redeliver it to another consumer. That way you can be sure that no message is lost, even if the workers occasionally die.

A timeout (30 minutes by default) is enforced on consumer delivery acknowledgement. This helps detect buggy (stuck) consumers that never acknowledge deliveries. 

channel.basic_qos(prefetch_count=N) uses basic_qos protocol to tell RabbitMQ not to give more than N message to a worker at a time. Or, in other words, don't dispatch a new message to a worker until it has processed and acknowledged the previous one

multi-message consumer

only one message consumer

producer

Producer send messages to an exchange

Producer does not even know if a message will be delivered to any queue at all. To ensure the message was delivered we should define  channel.confirm_delivery() on our channel. This operation slow down the publisher of messages because RabbitMQ confirms the message after load in IO. On our implementation the producer does not al

## References and tutorials

* [A pure python AMQP 0.9.1 library for connecting to the broker](https://pika.readthedocs.io/en/stable/)
* [RabbitMQ tutorial - "Hello world!" | RabbitMQ](https://www.rabbitmq.com/tutorials/tutorial-one-python)



