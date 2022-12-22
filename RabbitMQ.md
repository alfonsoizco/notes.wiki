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

### RabbitMQ has a web interface for managing the service in plugins

### Managing users and vhosts

Command line in /usr/lib/rabbitmq/bin
#### Add user:
`rabbitmqctl add_user <user> <passwd>`

#### Give a user a tag (used for assign roles):
`rabbitmqctl set_user_tags <user> <tag>`


#### Give a user permissions:
`rabbitmqctl set_permissions -p / <user> ".*" ".*" ".*"`

/ - Vhost. 
**".*"**
1. Read 
1. Write 
1. Configure

Now you can access the management console with that user.

### Vhost
Allow you to segment your queues in different envs. 

### Policies
* Allow to control the behaviour of users on queues and exchanges.
* The policy is applied on a vhost and inside you choose queues and/or exchanges based on pattern (regexp).
* **Priority** is used when policies conflict. Higher prio will be applied. 

### Limits
* Apply to Vhosts.
* You can set max num of connections. 

### RabbitMQ Env Vars
RABBITMQ_*: Variables. Check them to see configuration and location. 

### RabbitMQ config file

It uses Erland program language.

```
[

{rabbit,
  [
   
   {tcp_listeners, [{"127.0.0.1", 56728},
                    {"::1",       56728}]},
					
   {num_tcp_acceptors, 100},
   ]
   
}
   
{rabbitmq_shovel,
    [ {shovels, [{killer_push,
      [{sources,
        [{brokers,"amqp://vh1_user:vh1_user@52.35.147.127:5672/vh1_test"}]},
       {destinations,
        [{broker, "amqp://vh2_user:vh2_user@52.35.147.127:5672/vh2_test"}]},
       {queue, <<"hello3">>},
       {ack_mode, on_confirm},
       {reconnect_delay, 5}
      ]}
     ]
   }]
}


].
```

### Consumer and Published writthen in Python/Pika library
#### [Consumer.py](https://github.com/alfonsoizco/notes/blob/master/comsumer.py)
#### [Published.py](https://github.com/alfonsoizco/notes/blob/master/publisher.py)

## RabbitMQ Clusters
### Types of Nodes
* RAM Node - Faster. Risk of loose data. 
* Disk Node

Good practice to combine some Disk nodes and RAM nodes in the cluster.  

### Create a cluster
* There must be a master node in the cluster. 
* Add this env variable to bashrc and restart the service to make a node to resgiter with master.
* In order to allow running (slaves) nodes to communicate with master node they need a cookie. 
`/var/lib/rabbitmq/.erland.cookie`. They need to have the same cookie in master and running nodes. 

Check which host is master and slave nodes:
 
`rabbitmqctl cluster_status`

#### Howto add a running node to a cluster:

`RABBITMQ_NODENAME="rabbit@masternode"`

`masternode` hostname must resolv to host ip. 

Stop rabbitmq:
```
rabbitmqctl stop_app
service rabbitmq/server stop 
```

Join the cluster:
```
rabbitmqctl join_cluster rabbit@masternode [-ram]
```

Start rabbitmq:
```
service rabbitmq/server start
rabbitmqctl start_app
```

### Resoruces sharing in a cluster:
Any new user or virtualhost created in any cluster node it will be replicated to the other cluster members automatically.

A queue is in a node but all nodes are aware in which node is the queue and they will route any msg to that queue automatically. Queues are transparent in the cluster. 

### Federation:
#### What is it?
#### What is used for?

Upstream and Downstream. The messages travel from upstream to downstream. They can be exchanges or queues in both sides. It is away to send messages from a rabbit producer (exchange or queue) to another producer (exchange or queue), this way messages can be distributed to larger amounts of cunsumers or treated differently. 

`Upstream server -> Upstream Broker -> Downstream Server -> Downstream Broker [policy that says how to route the messages]`

There is not limmit of downstreams or upstreams. 

#### Types
Federated Exchanges
Federated Queues

### Shovels

Allow you to redirect messages from one queue to another. The queue in which shovel is defined has a rule to forward certain messages to another queue. It changes the route and send the message back to the exchange with the new route to the other queue. There are **dynamic** and **static** shovels. 

* Dynamic is configured dynamically through command or web interface and it does not need restart the service. 
* Static is configured in config file. 

### HA
Only availble on clusters with LAN
There is a muster and slaves.
There are 3 types of configurations:

HA MODE | HA Params     | Functionality
---------------------------------------
  All   | Not required  | All nodes in the cluster are mirrored.
Exactly |      N        | Exactly N nodes are mirrored.
 Nodes  |  nodenames    | Only Node names configured are mirrored. 
---------------------------------------

Another parameter is **ha-sync-mode**. If it is manually it will start to sync the queues to new nodes slaves when you trigger it. If it is automatic it will sync all content when the new node becomes available. 

It will copy/sync only the new messages from the moment the new node is added to the queue. It will not copy the existing messages from the queue. 