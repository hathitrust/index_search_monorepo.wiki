## RabbitMQ official website: [Installing RabbitMQ | RabbitMQ](https://www.rabbitmq.com/docs/download) 

# Initial requirements and decisions

**1. We dockerize the application**
`docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management`

**2. First iteration, we will use the pattern RPC (Remote Procedure Call)**
**3. Python client: Python client recommended by the RabbitMQ team: Pika 1.3.2**

**4) Protocol for messaging: AMQP 0.9.1 

### Initial requirements
A QueueProducer and a QueueConsumer class need:

a TCP connection

1 or * channels 

a queue_setup (exchanges, binds, dead-letter queue)

QueueProducer → publish_messages()

QueueConsumer → consume_messages()

Both class should reuse the logic to:

create the queue infrastructure

Check if queue is_ready

Reconnect if something went wrong 

The queue_setup consist on receives parameter to create the queue, the exchanges and the dead-letter queue. I’ll create a YML file with the queue set up for QueueConsumer and QueueProducer. I should create a class to transform a YML file into the attributes to initialize the queue. I want to have the class ChannelCreator to manage channels and connections. [Jira Ticket](https://hathitrust.atlassian.net/jira/software/c/projects/ETT/boards/242?selectedIssue=ETT-125)

QueueProducer:

channel_creator

TCP IP connection

Create several channels using the same connection

queue_setup

queue parameters

When queue_producer is inicialized - init() method - we check if the queue was created, if created ok, otherwise create_queue_setup.

Before publish a document we will check if channel exist, if exist then publish, otherwise a new channel should be created. We will use the queue_reconnect() method to ensure a new channel is created and this channel is updated on the queue_producer instance.

## References and tutorials

* [A pure python AMQP 0.9.1 library for connecting to the broker](https://pika.readthedocs.io/en/stable/)
* [RabbitMQ tutorial - "Hello world!" | RabbitMQ](https://www.rabbitmq.com/tutorials/tutorial-one-python)



