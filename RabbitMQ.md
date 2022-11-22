### Agents:
* Producer
* Consumer
* Message Broker: route the message deom producer to the write consumer.

### Message parts:
* Headers
* Body

### Process:
* Enqueue
* Dequeue

### AMQP: 
Advance Message Queue Protocol. Protocol used by RabbitMQ. It supports other protocols also:
* STOMP: Messaging protocol
* MQTT: Light Weitgh protocol
* HTTP: For management Plugins

### AMQP Offers:
* Msg Queuing
* Msg Routing
* Security
* Reliability
* Msg orientation

### RabbitMQ Entities:
Exchange
Binding
Queue

`Publisher -- send msg --> Exchanger --> Binding tells which queue send msg --> Queue <--> Consumer`

The msg is sent with attributes that are used by RabbitMQ and consummer. 
The consumer needs to ack that has consumed the message. If not RabbitMQ keeps the message.