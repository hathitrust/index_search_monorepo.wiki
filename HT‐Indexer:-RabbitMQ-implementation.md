## RabbitMQ official website: [Installing RabbitMQ | RabbitMQ](https://www.rabbitmq.com/docs/download) 

# Initial requirements and decisions

**1. We dockerize the application**
`docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management`

2. First iteration, we will use the **pattern RPC (Remote Procedure Call)**

3. Python client: Python client recommended by the RabbitMQ team: **Pika 1.3.2**

4. Protocol for messaging: **AMQP 0.9.1** 

### Initial requirements
* A **QueueProducer** and a **QueueConsumer** class need:

* One TCP connection per process accessing the queue.

* 1 or * channels 

* a queue_setup (exchanges, binds, dead-letter queue)

* QueueProducer → _publish_messages()_

* QueueConsumer → 

* Both classes should reuse the logic to:

> * Create the queue infrastructure

> * Check if the queue _is_ready()_

> * Reconnect if something went wrong 

> * The **queue_setup** consists of receiving parameters to create the queue, the exchanges, and the dead-letter queue. 

> * Create a YAML file with the queue set up for QueueConsumer and QueueProducer. 

> * Create a class to transform a YAML file into the attributes to initialize the queue. 

> * Create a class **ChannelCreator** to manage channels and connections. [Jira Ticket](https://hathitrust.atlassian.net/jira/software/c/projects/ETT/boards/242?selectedIssue=ETT-125)

> * QueueProducer will have one TCP/IP connection and create several channels using the same connection. It will have the queue_setup and the
queue parameters.

> * When _queue_producer_ is initialized - _init()_ method - we check if the queue was created, if created, ok, otherwise create_queue_setup.

> * Before publishing a document, we will check if a channel exists; if it exists, then publish; otherwise, a new channel should be created. 

> * We will use the _queue_reconnect()_ method to ensure a new channel is created and this channel is updated on the queue_producer instance.

## References and tutorials

* [A pure python AMQP 0.9.1 library for connecting to the broker](https://pika.readthedocs.io/en/stable/)
* [RabbitMQ tutorial - "Hello world!" | RabbitMQ](https://www.rabbitmq.com/tutorials/tutorial-one-python)



