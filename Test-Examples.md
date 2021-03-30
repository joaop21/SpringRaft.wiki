## Contents

1. <a href="#Distributed-Counter">Distributed Counter</a>
1. <a href="#Fault-Tolerant-Distributed-Counter">Fault-Tolerant Distributed Counter</a>
    1. <a href="#FTDC-Independent">Independent Configuration</a>
    1. <a href="#FTDC-Embedded">Embedded Configuration</a>

<!------------------------------------------------------>

<a name="Distributed-Counter" />

## Distributed Counter

<!------------------------------------------------------>

<a name="Fault-Tolerant-Distributed-Counter" />

## Fault-Tolerant Distributed Counter

This example follows on from the previous one, in the direction of what is intended at the end of this project. This example already uses the Raft implementations present in the root of the project. It represents a program that manages multiple counters that can be accessed, incremented and decremented. This example is implemented in both the servlet stack and the reactive stack, and in two different configurations for each of the stacks, which are independent and embedded respectively.

The deployment of this test example is well described [here](https://github.com/joaop21/SpringRaft/blob/main/test-examples/fault-tolerant-distributed-counter/README.md). The following subsections describe what is going on behind the deployment of each configuration, and behind each request made to the application.


<a name="FTDC-Independent" />

### Independent Configuration

<a href="images/FTDC-Independent.png">[[images/FTDC-Independent.png]]
_(Click for larger view)_ </a>

Using application servers apart from the Raft cluster requires deploying twice as many servers, as can be seen in the figure above (3 servers in the Raft cluster and 3 application servers).

The Raft cluster serves as a proxy for the application servers as they intercept all client requests, replicate them and only then invoke them on the application servers. All components of the infrastructure communicate using REST protocol.

<a href="images/FTDC-Independent-Request.png">[[images/FTDC-Independent-Request.png]]
_(Click for larger view)_ </a>

The figure above represents the whole process from the invocation of a request by a client until it receives a response. In this illustration the Raft node 8002 acts as the cluster leader, however if the request was invoked on another Raft node, it would be forwarded to the leader (8002).

1. The client invokes a REST request on the Raft cluster leader.
1. The leader invokes an appendEntries on the remaining nodes in the cluster with the new request.
1. The servers respond positively, meaning they have added it to their log.
1. The leader commits the entry with the request and in the next heartbeat makes sure to show that it has already committed the new entry, so that the other servers do the same.
1. After the entry is committed, then it can be applied to the state machine, which in this case means applying the client request to the application server.
1. The application server delivers the response to the request to the corresponding Raft node.
1. Finally, the leader delivers the response from the server to the client.


<a name="FTDC-Embedded" />

### Embedded Configuration

<a href="images/FTDC-Embedded.png">[[images/FTDC-Embedded.png]]
_(Click for larger view)_ </a>

By joining the Raft algorithm with the application, on the same application server, it will be necessary to deploy the exact number of servers that are intended to be operational.

The Raft algorithm serves as an internal proxy for the application because it intercepts all client requests, changes them, replicate them and only then invoke them on the application.

In this case, communication latency is reduced since both the algorithm and the application are on the same server.

<!------------------------------------------------------>
