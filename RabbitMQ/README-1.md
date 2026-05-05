RabbitMQ is a message broker that enables asynchronous communication between services.

👉 Instead of calling another service directly (like Feign), you send a message to a queue, and the other service processes it later.

🔁 Why RabbitMQ?

Problem (without MQ)
Service A calls Service B directly
If B is slow/down → A fails ❌
Solution (with RabbitMQ)
A sends message to queue
B consumes when ready ✅
👉 Loose coupling + reliability

--------------------------------------------------------------------------------------------

				┌───────────────┐
				│   Producer    │
				│ (Publisher)   │
				└──────┬────────┘
					   │  Message
					   ▼
				┌───────────────┐
				│   Exchange    │
				│ (Routing Hub) │
				└──────┬────────┘
					   │
			 ┌─────────┼─────────┐
			 │         │         │
			 ▼         ▼         ▼
		 ┌────────┐ ┌────────┐ ┌────────┐
		 │ Queue1 │ │ Queue2 │ │ Queue3 │
		 └────┬───┘ └────┬───┘ └────┬───┘
			  │          │          │
			  ▼          ▼          ▼
		 ┌────────┐ ┌────────┐ ┌────────┐
		 │Consumer│ │Consumer│ │Consumer│
		 │   A    │ │   B    │ │   C    │
		 └────────┘ └────────┘ └────────┘

--------------------------------------------------------------------------------------------

🟢 Producer
A producer is a service that creates and sends messages to an exchange in RabbitMQ.

🔵 Consumer
A consumer is a service that receives and processes messages from a queue.

🟡 Queue
A queue is a data structure inside the broker that stores messages until they are consumed.

🟣 Exchange
An exchange is a routing mechanism that receives messages from producers and routes them to appropriate queues based on rules.

🔀 Routing Key
A routing key is a string attribute attached to a message that the exchange uses to determine how to route the message to queues.

🔗 Binding
A binding is a relationship between an exchange and a queue that defines how messages are routed using routing keys.

Producer sends the message to the exchange 
exchange will routing the message to the queue with the help of routing key
and then consumer reads the message from queue

---------------------------------------------------------------------------------------------

1)docker pull rabbitmq:4.3.0-rc.0-management

2)docker run --rm -it -p 15672:15672 -p 5672:5672 rabbitmq:4.3.0-rc.0-management

3)Configuration in properties to connect

# RabbitMQ Connection
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest

4)Create configuration class and add beans for queue , exchange , routing key binding
for this we also have to configure queue name, exchange name, routing key name in app.properties

like this :-
rabbitmq.queue.name=rabbitmq_queue
rabbitmq.exchange.name=rabbitmq_exchange
rabbitmq.routing.key=rabbitmq_routing_key

5) Create a producer class where a RabbitTemplate is a predefined Spring AMQP class used by the producer to send messages to an exchange (or queue) using the convertAndSend method.

6) Create a consumer class where a method is annotated with @RabbitListener, specifying the queue name. This method will automatically consume and process messages whenever they arrive in the queue.


																												





