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

### Exchange Attributes:
#### Types:
**1. Default Exchange**
* Does not have a name
* Automatic binding with every queue
* Binding-keys will be the queue name
* Usefull for simple applicacions

**2. Direct Exchange**
* Does not have a name
* NO Automatic binding with every queue. It needs to be configured.

**3. Fanout Exchange**
* Routing key has not effect.
* Route a message to all queues (Broadcast)
(image)

**4. Topic Exchange**
* Similar to Direct Exchange.
* Routing key is compared with Binding Pattern insteand of Binding Key. It means it supports wildcard/matching regexp strings to match the binding with the key. 

**5. Header Exchange**
* Msg header is used to route the msg.
* Checks matches between headers and Binding Header.


#### Name
#### Durability
#### Auto-delete

### Msg Attributes: 
Used by exchange and bindings to route the msgs to the right queue. 

* Routing-key
* Header

The exchange uses the routing-key to choose the right binding-key. The Binging pass the msg, based on the binding-key, to the correct queue.