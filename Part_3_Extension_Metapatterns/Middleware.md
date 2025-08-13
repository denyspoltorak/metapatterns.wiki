## Middleware

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Middleware.png" alt="Middleware" width=100% align="middle"/>

_The line between disorder and order lies in logistics\._ Use a shared transport\.

<ins>Known as:</ins> \(Distributed\) Middleware\.

<ins>Aspects:</ins>

- Message Broker \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\],
- Deployment Manager \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Variants:</ins> Implementations differ in many dimensions\.

The following combined patterns include _Middleware_:

- \(with [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\) Message Bus \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\],
- \(with [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\) Service Mesh \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\],
- \(with an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) Event Mediator \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- \(with a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\) Persistent Event Log / Shared Event Store,
- \(with an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) and [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\) [Enterprise Service Bus](https://www.confluent.io/learn/enterprise-service-bus/) \(ESB\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Structure:</ins> A low\-level layer that provides connectivity\.

<ins>Type:</ins> Extension\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Separates connectivity concerns from the services that use it | May become a single point of failure |
| Transparent scaling of components | May increase latency |
| Available off the shelf | A generic _Middleware_ may not fit specific communication needs |


<ins>References:</ins> \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] has a lot of content on the implementation of messaging _Middleware_\. \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] features a chapter on _Middleware_\. However, those books are old\. \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] is about Kafka, but it goes too far advertising it as a [_Shared Event Store_](#persistent-event-log-shared-event-store)\. There is also a [Wikipedia article](https://en.wikipedia.org/wiki/Middleware_(distributed_applications))\.

Extracting transport into a separate layer relieves the components that implement business logic of the need to know the addresses and statuses of each other’s instances\. An industrial\-grade, third\-party _Middleware_ is likely to be more stable and provide better error recovery than anything an average company can afford to implement on its own\.

A _Middleware_ may function as:

- A _Message Broker_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] which provides a unified means of communication and implements some cross\-cutting concerns like the persisting or logging of messages\.
- A _Deployment Manager_ \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] which collects telemetry and manages service instances for error recovery and dynamic scaling\.


As _Middleware_ is ubiquitous and does not affect business logic, it is usually omitted from structural diagrams\.

<details>
<summary>#### Performance</summary>

A _Middleware_ may negatively affect performance when compared to direct communication between services\. Old implementations \(star topology\) relied on a _Broker_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] that used to add an extra network hop for each message and limited scalability\. Newer [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based variants avoid those drawbacks but are very complex and may have consistency issues \(according to the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)\)\.

A more subtle drawback is that transports supported or recommended by a _Middleware_ may be suboptimal for some of the interactions in your system, causing programmers to hack around the limitations or build higher\-level protocols on top of your _Middleware_\. Both cases can be ameliorated by adding means for direct communication between the services to bypass the _Middleware_ or by using multiple specialized kinds of _Middleware_\. However, that adds to the complexity of the system – the very issue the _Middleware_ promised to help with\.

</details>
<details>
<summary>#### Dependencies</summary>

Each service depends both on the _Middleware_ and on the API of every service it communicates with\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Middleware.png" alt="Middleware" width=100% align="middle"/>

You may decide to use an [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] over your _Middleware_ just in case you may need to change its vendor in the future\.

</details>
<details>
<summary>#### Applicability</summary>

_Middleware_ <ins>helps</ins>:

- _Multi\-component systems\._ When a service has several instances deployed which need to be accessed, its clients must know the addresses of \(or have channels to\) its instances and use an algorithm for instance selection\. As the number of services grows, so does the amount of information about the others that each of them needs to track\. Even worse, services sometimes crash or are being redeployed, requiring complicated algorithms that queue messages to deliver them in order once the service returns to life\. It makes all the sense to use a dedicated component that takes care of all of that\.
- _Dynamic scaling\._ It is good to have a single component that manages routes for interservice messaging to account for newly deployed \(or destroyed\) service instances\.
- [_Blue\-green deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html), [canary release](https://martinfowler.com/bliki/CanaryRelease.html), or [dark launching](https://martinfowler.com/bliki/DarkLaunching.html) \(traffic mirroring\)_\. It is easier to switch, whether fully or in part, to a new version of a service when the communication is centralized\.
- _System stability\._ Most implementations of _Middleware_ guarantee message delivery with unstable networks and failing components\. Many persist messages to be able to recover from failures of the _Middleware_ itself\.


_Middleware_ <ins>hurts</ins>:

- _Critical real\-time paths\._ An extra layer of message processing is bad for latency\. Such messages may need to bypass the _Middleware_\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Middleware.png" alt="Middleware" width=100% align="middle"/>

_Middleware_:

- Extends [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), or in rare cases, [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) or [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Can make a [_Bus of Buses_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#bottomup-hierarchy-bus-of-buses-network-of-networks) \([_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\) or be merged with other _extension metapatterns_ into several kinds of [_Combined Components_](../Part_3_Extension_Metapatterns/Combined_Component.md#combined-component)\.
- Is closely related to [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. A persistent _Middleware_ employs a _Shared Repository_\.
- Is usually implemented by a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) or [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) \(which is often based on a _Mesh_\)\.


</details>
### Variants by functionality

There are several dimensions of freedom with a _Middleware_, some of them may be configurable:

<details>
<summary>#### By addressing \(channels, actors, pub/sub, gossip\)</summary>

Systems vary in the way their components address each other:

- _Channels_ \(one to one\) – components which need to communicate establish a message channel between them\. Once created, the channel accepts messages or a data stream on its input end and transparently delivers them to its output end\. Examples: sockets, Unix pipes, and private chats\.
- _Actors_ \(many to one\) – each component has a public mailbox\. Any other component that knows its address or name may push a message into it\. Examples: e\-mail\.
- _Publish/subscribe_ \(one to many\) – a component can publish events to topics\. Other components subscribe to those topics and one or all of the subscribers receive copies of a published event\. Examples: IP multicast and subscriptions for e\-mail notifications\.
- [_Gossip_](https://highscalability.com/gossip-protocol-explained/) \(many to many\) – an instance of a component periodically synchronizes its version of the system's state with random other instances, which further spread the updates\. As time passes, more and more participants become aware of the changes in the system, leading to eventual consistency of the [_replicas_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) of the system's state\.


</details>
<details>
<summary>#### By flow \(notifications, request/confirm, RPC\)</summary>

Control flow may take one or more of the following approaches:

- _Notifications_ – a component sends a message about an event that occurred and does not really care about the further consequences or wait for a response\.
- _Request/confirm_ – a component sends a message which requests that another component does something and sends back the result\. The sender may execute other tasks meanwhile\. A request usually includes a unique id that will be added to the confirmation for the _Middleware_ to know which of the requests in progress the confirmation belongs to\.
- _Remote procedure call_ \(RPC\) is usually built on top of a request/confirm protocol\. The difference is that the sender blocks on the _Middleware_ while waiting for the confirmation, thus to the application code the whole process of sending the request and waiting for the confirmation looks like a single method call\.


</details>
<details>
<summary>#### By delivery guarantee</summary>

If the transport \(network\) or the destination fails, a message may not be processed, or may be processed twice because of retries\. A _Middleware_ may [promise to deliver messages](https://blog.bytebytego.com/p/at-most-once-at-least-once-exactly):

- _Exactly once_\. This is the slowest case which is [implemented through distributed transactions](https://docs.confluent.io/kafka/design/delivery-semantics.html)\. If the network, _Middleware_, or the message handler fails, there is no side effect, and the whole process of delivering and executing the message is repeated\. The _exactly once_ contract is used for financial systems where money should never disappear or duplicate during a transfer\.
- _At least once_\. On failure the message is redelivered, but the previous message could have already been processed \(if only the confirmation was lost\), thus there is a chance for a message to be processed twice\. If the message is _idempotent_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], meaning that it sets a value \(x = 42\) instead of incrementing or decrementing it \(x = x \+ 2\), then we can more or less safely process it multiple times \(x = 42; x = 42; x = 42;\) and use the relatively fast _exactly once_ guarantee\.
- _At most once_\. If anything fails, the message is lost and never retried\. This is the fastest of the three guarantees, suitable for such monitoring applications as weather sensors – it is not too bad if a single temperature measurement disappears when you receive hundreds of them every day\.
- _At will_ \(no guarantee\)\. As with the bare [UDP transport](https://en.wikipedia.org/wiki/User_Datagram_Protocol#Reliability_and_congestion_control), a message may disappear, become duplicated, or arrive out of order\. That fits real\-time streaming protocols \(video or audio calls\) where it is acceptable to skip a frame while a frame coming too late is of no use at all\. Each frame contains its sequence number, and it is up to the application to reorder and deduplicate the frames it receives\.


</details>
<details>
<summary>#### By persistence</summary>

A _Middleware_ with a delivery guarantee needs to store messages whose delivery has not yet been confirmed\. They may be:

- Written to a database of the _broker_\.
- Persisted in a distributed database in brokerless \([_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\) systems\.
- Replicated over an in\-memory _Mesh_ storage \(like [_Data Grid_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)\)\.


If the messages are stored indefinitely, the _Middleware_ becomes a _Persistent [Event Log_](https://medium.com/sundaytech/event-sourcing-audit-logs-and-event-logs-deb8f3c54663) or even a _Shared [Event Store_](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87) with the schemas of the stored events coupling the involved services \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] just like the database schema does in [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.

</details>
<details>
<summary>#### By structure \(Microkernel, Mesh, Broker\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Misc/Middleware.png" alt="Middleware" width=100% align="middle"/>

A _Middleware_ may be:

- Implemented by an underlying operating or virtualization system \(see [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\)\.
- Run as a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) of identical modules co\-deployed with the distributed components as [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar)\.
- Rely on a single _broker_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] for coordination\.


The last configuration is simpler but features a single point of failure unless multiple instances of the broker are deployed and kept synchronized\.

</details>
### Examples of merging Middleware and other metapatterns

There are several patterns which extend _Middleware_ with other functions: 

<details>
<summary>#### Message Bus</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Message Bus.png" alt="Message Bus" width=100% align="middle"/>

A _Message Bus_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] employs one or more [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per service to let the services intercommunicate even if they differ in protocols\. That helps to integrate legacy services without much change to their code but it degrades overall performance as up to two protocol translations per message are involved\.

</details>
<details>
<summary>#### Service Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Microservices" width=100% align="middle"/>

_Service Mesh_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a smart [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based _Middleware_ that manages service instances and employs at least one co\-located [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) \(called [_Sidecar_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\) per service instance deployed\. The _Sidecars_ may provide protocol translation and cover cross\-cutting concerns such as encryption or logging\. They make a good place for shared libraries\.

The internals of [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) are discussed in the [_Mesh_ chapter](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\.

</details>
<details>
<summary>#### Event Mediator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Event Mediator.png" alt="Event Mediator" width=100% align="middle"/>

_Event Mediator_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], which pervades both [_Event\-Driven Architecture_s](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) and [_Nanoservices_](../Part_2_Basic_Metapatterns/Pipeline.md#function-as-a-service-faas-nanoservices-pipelined), melds a _Middleware_ \(used for delivery of messages\) and an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(that coordinates high\-level use cases\)\. A message arrives to a service and is responded to without any explicit component on the service’s side – it appears _out of thin Middleware_ which implements the entire integration logic\.

Slightly more details on the _Event Mediator_ are [provided in the _Orchestrator_ chapter](../Part_3_Extension_Metapatterns/Orchestrator.md#event-mediator)\.

</details>
<details>
<summary>#### Persistent Event Log, Shared Event Store</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Middleware - Shared Event Store.png" alt="Middleware - Shared Event Store" width=100% align="middle"/>

When a _Middleware_ persists messages, it takes on the function \(and drawbacks\) of a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. A _Persistent Event Log_ allows to replay incoming events for a given service \(to help a debug session or fix data corrupted by a bug\) while a _Shared Event Store_ also captures changes of the internal states of the services \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\], [replacing their private databases](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87)\. However, with either approach, changing an event field impacts all the services that use the event and may involve rewriting the entire event log \(system’s history\) \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\.

This pattern is detailed in the [_Combined Component_ chapter](../Part_3_Extension_Metapatterns/Combined_Component.md#persistent-event-log-shared-event-store)\.

</details>
<details>
<summary>#### Enterprise Service Bus \(ESB\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Enterprise Service Bus.png" alt="Enterprise Service Bus" width=100% align="middle"/>

[_Enterprise Service Bus_](https://www.confluent.io/learn/enterprise-service-bus/) \(_ESB_\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a mixture of _Message Bus_ and _Event Mediator_\. A _ESB_ blends a _Middleware_ and an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) and adds an [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per service as a topping\. It emerged to connect components that originated in incompatible networks of organizations that had been acquired by a corporation\.

See the [chapter about _Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa)\.

</details>
### Evolutions

A _Middleware_ is unlikely to be removed \(though it may be replaced\) once it is built into a system\. There are few evolutions for _Middleware_ because it is usually a third\-party product and thus unlikely to be modified in\-house:

- If the _Middleware_ in use does not fit the preferred mode of communication between some of your services, there is the option to deploy a second, specialized _Middleware_\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Middleware add Middleware.png" alt="Middleware add Middleware" width=100% align="middle"/>

- If several existing systems need to be merged, that is accomplished by adding yet another layer of _Middleware_, resulting in a [_Bottom\-up Hierarchy](../Part_4_Fragmented_Metapatterns/Hierarchy.md#bottomup-hierarchy-bus-of-buses-network-of-networks) \(Bus of Buses\)_\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Middleware to Bus of Buses.png" alt="Middleware to Bus of Buses" width=100% align="middle"/>

### Summary

A _Middleware_ is a ready\-to\-use component that provides a system of services with means of communication, scalability, and error recovery\. It is very common in distributed backends\.

