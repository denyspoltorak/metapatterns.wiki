# Middleware

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Middleware.png" alt="Middleware" width=100% align="middle"/>

*The line between disorder and order lies in logistics\.* Use a shared transport\.

<ins>Known as:</ins> \(Distributed\) Middleware\.

<ins>Aspects:</ins>

- Message Broker \[[POSA1](Appendix_B_Books_referenced_#peaa), [POSA4](Appendix_B_Books_referenced_#posa3), [EIP](Appendix_B_Books_referenced_#deds), [MP](Appendix_B_Books_referenced_#lddd)\],
- Deployment Manager \[[SAP](Appendix_B_Books_referenced_#sahp), [FSA](Appendix_B_Books_referenced_#eip)\]\.


<ins>Variants:</ins> Implementations differ in many dimensions\.

The following combined patterns include *Middleware*:

- \(with *[Adapters](Proxy#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)*\) Message Bus \[[EIP](Appendix_B_Books_referenced_#deds)\],
- \(with *[Proxies](Proxy#proxy)*\) Service Mesh \[[FSA](Appendix_B_Books_referenced_#eip), [MP](Appendix_B_Books_referenced_#lddd)\],
- \(with an *[Orchestrator](Orchestrator#orchestrator)*\) Event Mediator \[[FSA](Appendix_B_Books_referenced_#eip)\],
- \(with a *[Shared Repository](Shared_Repository#shared-repository)*\) Persistent Event Log / Shared Event Store,
- \(with an *[Orchestrator](Orchestrator#orchestrator)* and *[Adapters](Proxy#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)*\) [Enterprise Service Bus](https://www.confluent.io/learn/enterprise-service-bus/) \(ESB\) \[[FSA](Appendix_B_Books_referenced_#eip)\]\.


<ins>Structure:</ins> A low\-level layer that provides connectivity\.

<ins>Type:</ins> Extension\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Separates connectivity concerns from the services that use it | May become a single point of failure |
| Transparent scaling of components | May increase latency |
| Available off the shelf | A generic *Middleware* may not fit specific communication needs |


<ins>References:</ins> \[[EIP](Appendix_B_Books_referenced_#deds)\] has a lot of content on the implementation of messaging *Middleware*\. \[[POSA4](Appendix_B_Books_referenced_#posa3)\] features a chapter on *Middleware*\. However, those books are old\. \[[DEDS](Appendix_B_Books_referenced_#dds)\] is about Kafka, but it goes too far advertising it as a *[Shared Event Store](#persistent-event-log-shared-event-store)*\. There is also a [Wikipedia article](https://en.wikipedia.org/wiki/Middleware_(distributed_applications))\.

Extracting transport into a separate layer relieves the components that implement business logic of the need to know the addresses and statuses of each other’s instances\. An industrial\-grade, third\-party *Middleware* is likely to be more stable and provide better error recovery than anything an average company can afford to implement on its own\.

A *Middleware* may function as:

- A *Message Broker* \[[POSA1](Appendix_B_Books_referenced_#peaa), [POSA4](Appendix_B_Books_referenced_#posa3), [EIP](Appendix_B_Books_referenced_#deds), [MP](Appendix_B_Books_referenced_#lddd)\] which provides a unified means of communication and implements some cross\-cutting concerns like the persisting or logging of messages\.
- A *Deployment Manager* \[[SAP](Appendix_B_Books_referenced_#sahp), [FSA](Appendix_B_Books_referenced_#eip)\] which collects telemetry and manages service instances for error recovery and dynamic scaling\.


As *Middleware* is ubiquitous and does not affect business logic, it is usually omitted from structural diagrams\.

<details>
<summary>

### Performance
</summary>

A *Middleware* may negatively affect performance when compared to direct communication between services\. Old implementations \(star topology\) relied on a *Broker* \[[POSA1](Appendix_B_Books_referenced_#peaa), [POSA4](Appendix_B_Books_referenced_#posa3), [EIP](Appendix_B_Books_referenced_#deds)\] that used to add an extra network hop for each message and limited scalability\. Newer *[Mesh](Mesh#mesh)*\-based variants avoid those drawbacks but are very complex and may have consistency issues \(according to the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)\)\.

A more subtle drawback is that transports supported or recommended by a *Middleware* may be suboptimal for some of the interactions in your system, causing programmers to hack around the limitations or build higher\-level protocols on top of your *Middleware*\. Both cases can be ameliorated by adding means for direct communication between the services to bypass the *Middleware* or by using multiple specialized kinds of *Middleware*\. However, that adds to the complexity of the system – the very issue the *Middleware* promised to help with\.

</details>

<details>
<summary>

### Dependencies
</summary>

Each service depends both on the *Middleware* and on the API of every service it communicates with\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Middleware.png" alt="Middleware" width=100% align="middle"/>

You may decide to use an *[Anticorruption Layer](Proxy#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)* \[[DDD](Appendix_B_Books_referenced_#appendix-b-books-referenced)\] over your *Middleware* just in case you may need to change its vendor in the future\.

</details>

<details>
<summary>

### Applicability
</summary>

*Middleware* <ins>helps</ins>:

- *Multi\-component systems\.* When a service has several instances deployed which need to be accessed, its clients must know the addresses of \(or have channels to\) its instances and use an algorithm for instance selection\. As the number of services grows, so does the amount of information about the others that each of them needs to track\. Even worse, services sometimes crash or are being redeployed, requiring complicated algorithms that queue messages to deliver them in order once the service returns to life\. It makes all the sense to use a dedicated component that takes care of all of that\.
- *Dynamic scaling\.* It is good to have a single component that manages routes for interservice messaging to account for newly deployed \(or destroyed\) service instances\.
- *[Blue\-green deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html), [canary release](https://martinfowler.com/bliki/CanaryRelease.html), or [dark launching](https://martinfowler.com/bliki/DarkLaunching.html) \(traffic mirroring\)*\. It is easier to switch, whether fully or in part, to a new version of a service when the communication is centralized\.
- *System stability\.* Most implementations of *Middleware* guarantee message delivery with unstable networks and failing components\. Many persist messages to be able to recover from failures of the *Middleware* itself\.


*Middleware* <ins>hurts</ins>:

- *Critical real\-time paths\.* An extra layer of message processing is bad for latency\. Such messages may need to bypass the *Middleware*\.


</details>

<details>
<summary>

### Relations
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Middleware.png" alt="Middleware" width=100% align="middle"/>

*Middleware*:

- Extends *[Services](Services#services)*, *[Service\-Oriented Architecture](Service_Oriented_Architecture_SOA_#serviceoriented-architecture-soa)*, or in rare cases, *[Shards](Shards#shards)* or *[Layers](Layers#layers)*\.
- Can make a *[Bus of Buses](Hierarchy#bottomup-hierarchy-bus-of-buses-network-of-networks)* \(*[Hierarchy](Hierarchy#hierarchy)*\) or be merged with other *extension metapatterns* into several kinds of *[Combined Components](Combined_Component#combined-component)*\.
- Is closely related to *[Shared Repository](Shared_Repository#shared-repository)*\. A persistent *Middleware* employs a *Shared Repository*\.
- Is usually implemented by a *[Mesh](Mesh#mesh)* or *[Microkernel](Microkernel#microkernel)* \(which is often based on a *Mesh*\)\.


</details>

## Variants by functionality

There are several dimensions of freedom with a *Middleware*, some of them may be configurable:

<details>
<summary>

### By addressing \(channels, actors, pub/sub, gossip\)
</summary>

Systems vary in the way their components address each other:

- *Channels* \(one to one\) – components which need to communicate establish a message channel between them\. Once created, the channel accepts messages or a data stream on its input end and transparently delivers them to its output end\. Examples: sockets, Unix pipes, and private chats\.
- *Actors* \(many to one\) – each component has a public mailbox\. Any other component that knows its address or name may push a message into it\. Examples: e\-mail\.
- *Publish/subscribe* \(one to many\) – a component can publish events to topics\. Other components subscribe to those topics and one or all of the subscribers receive copies of a published event\. Examples: IP multicast and subscriptions for e\-mail notifications\.
- *[Gossip](https://highscalability.com/gossip-protocol-explained/)* \(many to many\) – an instance of a component periodically synchronizes its version of the system's state with random other instances, which further spread the updates\. As time passes, more and more participants become aware of the changes in the system, leading to eventual consistency of the *[replicas](Shards#persistent-copy-replica)* of the system's state\.


</details>

<details>
<summary>

### By flow \(notifications, request/confirm, RPC\)
</summary>

Control flow may take one or more of the following approaches:

- *Notifications* – a component sends a message about an event that occurred and does not really care about the further consequences or wait for a response\.
- *Request/confirm* – a component sends a message which requests that another component does something and sends back the result\. The sender may execute other tasks meanwhile\. A request usually includes a unique id that will be added to the confirmation for the *Middleware* to know which of the requests in progress the confirmation belongs to\.
- *Remote procedure call* \(RPC\) is usually built on top of a request/confirm protocol\. The difference is that the sender blocks on the *Middleware* while waiting for the confirmation, thus to the application code the whole process of sending the request and waiting for the confirmation looks like a single method call\.


</details>

<details>
<summary>

### By delivery guarantee
</summary>

If the transport \(network\) or the destination fails, a message may not be processed, or may be processed twice because of retries\. A *Middleware* may [promise to deliver messages](https://blog.bytebytego.com/p/at-most-once-at-least-once-exactly):

- *Exactly once*\. This is the slowest case which is [implemented through distributed transactions](https://docs.confluent.io/kafka/design/delivery-semantics.html)\. If the network, *Middleware*, or the message handler fails, there is no side effect, and the whole process of delivering and executing the message is repeated\. The *exactly once* contract is used for financial systems where money should never disappear or duplicate during a transfer\.
- *At least once*\. On failure the message is redelivered, but the previous message could have already been processed \(if only the confirmation was lost\), thus there is a chance for a message to be processed twice\. If the message is *idempotent* \[[MP](Appendix_B_Books_referenced_#lddd)\], meaning that it sets a value \(x = 42\) instead of incrementing or decrementing it \(x = x \+ 2\), then we can more or less safely process it multiple times \(x = 42; x = 42; x = 42;\) and use the relatively fast *exactly once* guarantee\.
- *At most once*\. If anything fails, the message is lost and never retried\. This is the fastest of the three guarantees, suitable for such monitoring applications as weather sensors – it is not too bad if a single temperature measurement disappears when you receive hundreds of them every day\.
- *At will* \(no guarantee\)\. As with the bare [UDP transport](https://en.wikipedia.org/wiki/User_Datagram_Protocol#Reliability_and_congestion_control), a message may disappear, become duplicated, or arrive out of order\. That fits real\-time streaming protocols \(video or audio calls\) where it is acceptable to skip a frame while a frame coming too late is of no use at all\. Each frame contains its sequence number, and it is up to the application to reorder and deduplicate the frames it receives\.


</details>

<details>
<summary>

### By persistence
</summary>

A *Middleware* with a delivery guarantee needs to store messages whose delivery has not yet been confirmed\. They may be:

- Written to a database of the *broker*\.
- Persisted in a distributed database in brokerless \(*[Mesh](Mesh#mesh)*\) systems\.
- Replicated over an in\-memory *Mesh* storage \(like *[Data Grid](Shared_Repository#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)*\)\.


If the messages are stored indefinitely, the *Middleware* becomes a *Persistent [Event Log](https://medium.com/sundaytech/event-sourcing-audit-logs-and-event-logs-deb8f3c54663)* or even a *Shared [Event Store](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87)* with the schemas of the stored events coupling the involved services \[[DEDS](Appendix_B_Books_referenced_#dds)\] just like the database schema does in *[Shared Repository](Shared_Repository#shared-repository)*\.

</details>

<details>
<summary>

### By structure \(Microkernel, Mesh, Broker\)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Misc/Middleware.png" alt="Middleware" width=100% align="middle"/>

A *Middleware* may be:

- Implemented by an underlying operating or virtualization system \(see *[Microkernel](Microkernel#microkernel)*\)\.
- Run as a *[Mesh](Mesh#mesh)* of identical modules co\-deployed with the distributed components as *[Sidecars](Proxy#on-the-system-side-sidecar)*\.
- Rely on a single *broker* \[[POSA1](Appendix_B_Books_referenced_#peaa), [POSA4](Appendix_B_Books_referenced_#posa3), [EIP](Appendix_B_Books_referenced_#deds)\] for coordination\.


The last configuration is simpler but features a single point of failure unless multiple instances of the broker are deployed and kept synchronized\.

</details>

## Examples of merging Middleware and other metapatterns

There are several patterns which extend *Middleware* with other functions: 

<details>
<summary>

### Message Bus
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Message Bus.png" alt="Message Bus" width=100% align="middle"/>

A *Message Bus* \[[EIP](Appendix_B_Books_referenced_#deds)\] employs one or more *[Adapters](Proxy#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)* per service to let the services intercommunicate even if they differ in protocols\. That helps to integrate legacy services without much change to their code but it degrades overall performance as up to two protocol translations per message are involved\.

</details>

<details>
<summary>

### Service Mesh
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Microservices" width=100% align="middle"/>

*Service Mesh* \[[FSA](Appendix_B_Books_referenced_#eip), [MP](Appendix_B_Books_referenced_#lddd)\] is a smart *[Mesh](Mesh#mesh)*\-based *Middleware* that manages service instances and employs at least one co\-located *[Proxy](Proxy#proxy)* \(called *[Sidecar](Proxy#on-the-system-side-sidecar)* \[[DDS](Appendix_B_Books_referenced_#ddia)\]\) per service instance deployed\. The *Sidecars* may provide protocol translation and cover cross\-cutting concerns such as encryption or logging\. They make a good place for shared libraries\.

The internals of *[Service Mesh](Mesh#service-mesh)* are discussed in the *[Mesh* chapter](Mesh#mesh)\.

</details>

<details>
<summary>

### Event Mediator
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Event Mediator.png" alt="Event Mediator" width=100% align="middle"/>

*Event Mediator* \[[FSA](Appendix_B_Books_referenced_#eip)\], which pervades both *[Event\-Driven Architecture*s](Pipeline#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) and *[Nanoservices](Pipeline#function-as-a-service-faas-nanoservices-pipelined)*, melds a *Middleware* \(used for delivery of messages\) and an *[Orchestrator](Orchestrator#orchestrator)* \(that coordinates high\-level use cases\)\. A message arrives to a service and is responded to without any explicit component on the service’s side – it appears *out of thin Middleware* which implements the entire integration logic\.

Slightly more details on the *Event Mediator* are [provided in the *Orchestrator* chapter](Orchestrator#event-mediator)\.

</details>

<details>
<summary>

### Persistent Event Log, Shared Event Store
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Middleware - Shared Event Store.png" alt="Middleware - Shared Event Store" width=100% align="middle"/>

When a *Middleware* persists messages, it takes on the function \(and drawbacks\) of a *[Shared Repository](Shared_Repository#shared-repository)*\. A *Persistent Event Log* allows to replay incoming events for a given service \(to help a debug session or fix data corrupted by a bug\) while a *Shared Event Store* also captures changes of the internal states of the services \[[DEDS](Appendix_B_Books_referenced_#dds)\], [replacing their private databases](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87)\. However, with either approach, changing an event field impacts all the services that use the event and may involve rewriting the entire event log \(system’s history\) \[[DEDS](Appendix_B_Books_referenced_#dds)\]\.

This pattern is detailed in the *[Combined Component* chapter](Combined_Component#persistent-event-log-shared-event-store)\.

</details>

<details>
<summary>

### Enterprise Service Bus \(ESB\)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Enterprise Service Bus.png" alt="Enterprise Service Bus" width=100% align="middle"/>

*[Enterprise Service Bus](https://www.confluent.io/learn/enterprise-service-bus/)* \(*ESB*\) \[[FSA](Appendix_B_Books_referenced_#eip)\] is a mixture of *Message Bus* and *Event Mediator*\. A *ESB* blends a *Middleware* and an *[Orchestrator](Orchestrator#orchestrator)* and adds an *[Adapter](Proxy#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)* per service as a topping\. It emerged to connect components that originated in incompatible networks of organizations that had been acquired by a corporation\.

See the [chapter about *Service\-Oriented Architecture](Service_Oriented_Architecture_SOA_#enterprise-soa)*\.

</details>

## Evolutions

A *Middleware* is unlikely to be removed \(though it may be replaced\) once it is built into a system\. There are few evolutions for *Middleware* because it is usually a third\-party product and thus unlikely to be modified in\-house:

- If the *Middleware* in use does not fit the preferred mode of communication between some of your services, there is the option to deploy a second, specialized *Middleware*\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Middleware add Middleware.png" alt="Middleware add Middleware" width=100% align="middle"/>

- If several existing systems need to be merged, that is accomplished by adding yet another layer of *Middleware*, resulting in a *[Bottom\-up Hierarchy](Hierarchy#bottomup-hierarchy-bus-of-buses-network-of-networks) \(Bus of Buses\)*\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Middleware to Bus of Buses.png" alt="Middleware to Bus of Buses" width=100% align="middle"/>

## Summary

A *Middleware* is a ready\-to\-use component that provides a system of services with means of communication, scalability, and error recovery\. It is very common in distributed backends\.

