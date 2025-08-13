## Mesh

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Mesh.png" alt="Mesh" width=100% align="middle"/>

_Hive mind\._ Go decentralized\.

<ins>Known as:</ins> Mesh, Grid\.

<ins>Aspects:</ins> those of [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.

<ins>Variants:</ins> _Meshes_ vary greatly\. Examples include:

- [Peer\-to\-Peer Networks](https://en.wikipedia.org/wiki/Peer-to-peer),
- Leaf\-Spine Architecture / [Spine\-Leaf Architecture](https://www.geeksforgeeks.org/spine-leaf-architecture/),
- Actors,
- [Service Mesh](https://buoyant.io/service-mesh-manifesto) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\],
- [Space\-Based Architecture](https://en.wikipedia.org/wiki/Space-based_architecture) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Structure:</ins> A system of interconnected [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) which usually make a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.

<ins>Type:</ins> Implementation\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| No single point of failure | Overhead in administration and security |
| The system is able to self\-heal | Performance is likely to suffer |
| Great scalability | The _Mesh_ itself is very hard to debug |
| Available off the shelf | Unreliable communication must be accounted for in the code |


<ins>References:</ins> [Wikipedia](https://en.wikipedia.org/wiki/Network_topology#Classification) and \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] on topology and protocols\. \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] on _Service Mesh_ and _Space\-Based Architecture_\. A [long](https://buoyant.io/service-mesh-manifesto) and [short](https://www.oracle.com/cloud/cloud-native/service-mesh/what-is-a-service-mesh/) article on _Service Mesh_\.

If a system is required to survive faults, all of its components must be both [_sharded_](../Part_2_Basic_Metapatterns/Shards.md#shards) and interconnected, which makes a _Mesh_ – a network of interacting instances \(_nodes_\)\. In most cases the lower layer of a _shard_ implements connectivity while the business logic resides in its upper layer\(s\)\. Whilst the connectivity component tends to be identical in every node of a system, the upper components may be identical – forming [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), or different – forming [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.

Most _Meshes_ support adding and removing parts of their networks dynamically, which allows for scaling up, scaling down, and fault recovery\. That is achieved through a flexible network topology, which has the chance of missing or duplicating requests, which may lead to a single action being executed by two instances of a service in parallel or by the same instance twice\. Moreover, _Mesh_\-mediated communication is likely to be slower than direct one\.

<details>
<summary>#### Performance</summary>

In most \(all?\) implementations the user _application_ is colocated with a _node_ of the _Mesh_, thus communicating through the _Mesh_ does not add an extra network hop \(which would strongly degrade performance\)\. However, that holds true only when the _Mesh node_ knows the destination of the message it should send – when it has already established a communication channel towards it\. Finding a new destination may not always be easy and would often require consulting registries and sometimes waiting for the network topology to stabilize, which may involve timeouts \(like the ones you could have experienced with torrents\)\. On the other hand, no other architecture is known to seamlessly support huge networks\.

</details>
<details>
<summary>#### Dependencies</summary>

_Mesh_, being a _sharded Middleware_, inherits dependencies from both of its parent metapatterns:

- As with [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), the services that run over a _Mesh_ depend both on the _Mesh’s API_ and on each other \(or on a shared message format, aka [_Stamp Coupling_](../Part_3_Extension_Metapatterns/Shared_Repository.md#inexact-stamp-coupling), or a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) if they [use one for communication](../Part_1_Foundations/Arranging_communication.md#shared-data)\)\.
- As with [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), the nodes of the _Mesh_ should communicate through a backward\- and forward\-compatible protocol as there will likely be periods of time when multiple versions of the _Mesh_ nodes coexist\.


</details>
<details>
<summary>#### Applicability</summary>

_Mesh_ <ins>is perfect</ins> for:

- _Dynamic scaling\._ Instances of services may be quickly added or removed\.
- _High availability\._ A _Mesh_ is very hard to disable or kill because it both creates new instances of failed services and finds routes around failed connections\.


_Mesh_ <ins>fails</ins> in:

- _Low latency domains\._ Spreading information through a _Mesh_ is slow and sometimes unreliable\.
- _Security\-critical systems\._ A public _Mesh_ exposes a high attack surface while the scalability of private deployments is limited by the installed hardware\.
- _Quick and dirty programming_\. The possible message duplication may cause evil bugs if you ignore the risks\.


</details>
<details>
<summary>#### Relations</summary>

_Mesh_:

- Misuses [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\.
- Uses [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Is the base for running multiple instances of a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers), or [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.
- Implements a distributed [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), or [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\.


</details>
### Variants

_Meshes_ are known to vary:

<details>
<summary>#### By structure</summary>

The connections in a _Mesh_ may be:

- _Structured_ or _pre\-defined_ – the _Mesh_ is pre\-designed and hard\-wired\. This kind of topology provides redundancy but not scalability\.
- _Unstructured_ or _ad\-hoc_ – _nodes_ can be added and removed at runtime, causing restructuring of the _Mesh_\.


</details>
<details>
<summary>#### By connectivity</summary>

Each _node_ is:

- Connected to all other nodes – a _fully connected Mesh_\. Such _Meshes_ are limited in size because the number of interconnections grows as a square of the number of nodes\. Notwithstanding, they offer the best communication speed and delivery guarantees\.
- Connected to some other nodes\. There are many possible [_topologies_](https://en.wikipedia.org/wiki/Network_topology#Classification) with the correct choice for any given task better left to experts\.


</details>
<details>
<summary>#### By the number of mesh layers</summary>

The connected _nodes_ of a _Mesh_ may be:

- Identical \(one\-layer _Mesh_\)\. A node behaves according to its site in the network\.
- Specialized \(multi\-layer _Mesh_\)\. Some nodes implement _trunk_ \(route messages and control the topology\) while others are _leaves_ \(run user applications\)\.


</details>
### Examples

<details>
<summary>#### Peer\-to\-Peer Networks</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/P2P.png" alt="P2P" width=100% align="middle"/>

[_Peer to Peer_](https://en.wikipedia.org/wiki/Peer-to-peer) \(_P2P_\) networks are intended for massive resource sharing over unstable connections\. The _resource_ in question may be data \(torrents, blockchain, [P2PTV](https://en.wikipedia.org/wiki/P2PTV)\), CPU time \([volunteer computing](https://en.wikipedia.org/wiki/Volunteer_computing), [distributed compilation](https://en.wikipedia.org/wiki/Distcc)\), or Internet access \([Tor](https://en.wikipedia.org/wiki/Tor_(network)), [I2P](https://en.wikipedia.org/wiki/I2P)\)\. In most cases it is shared over an _unstructured_ \(as participants join and leave\) _2\-layer_ \(there are dedicated servers that register and coordinate users\) network which is [_overlaid_](https://en.wikipedia.org/wiki/Overlay_network) on top of the Internet\. All the leaf nodes run identical narrowly specialized software \(i\.e\. either file sharing or blockchain but not both at once\) which provides the clients with access to resources of other nodes, making a kind of distributed [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) or [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.

Examples: torrent, onion routing \(Tor\), blockchain\.

</details>
<details>
<summary>#### Leaf\-Spine Architecture, Spine\-Leaf Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Leaf-Spine.png" alt="Leaf-Spine" width=81% align="middle"/>

This [datacenter network architecture](https://www.geeksforgeeks.org/spine-leaf-architecture/) is a rare example of a _structured fully connected Mesh_\. It consists of client\-facing \(_leaf_\) and internal \(_spine_\) switches\. Each _leaf_ is connected to every _spine_, allowing for very high bandwidth \(by distributing the traffic over multiple routes\) that is almost insensitive to failures of individual hardware as there are always many parallel connections\.

</details>
<details>
<summary>#### Actors</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Actors.png" alt="Actors" width=100% align="middle"/>

A system of _Actors_ may be classified as a _fully connected Mesh_ with the actors’ message queues being the nodes of the _Mesh_\. Any actor can post messages to the queue of any other actor it knows about, as all the actors share a virtual namespace or physical address space\.

</details>
<details>
<summary>#### Service Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Service Mesh.png" alt="Service Mesh" width=100% align="middle"/>

A [_Service Mesh_](https://buoyant.io/service-mesh-manifesto) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a distributed [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) for running [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices)\. It is a 2\-layer _Mesh_ which contains one or few management nodes \(_control plane_\) and many user nodes \(_data plane_\)\. Each data plane node colocates:

- A _mesh engine node_ that deals with connectivity,
- One or more [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] \([_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) where the support of _cross\-cutting concerns_ – the identical code for use by every service, e\.g\. logging or encryption – resides\),
- A user _application_ \(_microservice_\) that differs from node to node\.


The control plane \(re\-\)starts, updates, scales, and collects statistics from the nodes of the data plane\.

_Service Mesh_ addresses some of the weaknesses of naive [_Services_](../Part_2_Basic_Metapatterns/Services.md#services): it provides tools for centralized management and allows for virtual [sharing](../Part_6_Analytics/Comparison_of_architectural_patterns.md#sharing-functionality-or-data-among-services) \(through creating physical copies\) of libraries to be accessed by all the service instances\. It also takes care of scaling and load balancing\. 

Ready\-to\-use _Service Mesh_ frameworks are popular with the _Microservices_ architecture\.

</details>
<details>
<summary>#### Space\-Based Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Space-Based Architecture.png" alt="Space-Based Architecture" width=100% align="middle"/>

[_Space\-Based Architecture_](https://en.wikipedia.org/wiki/Space-based_architecture) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a kind of [_Service Mesh_](#service-mesh) with an integrated [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) \(a [_tuple space_](https://en.wikipedia.org/wiki/Tuple_space) – shared dictionary – called [_Data Grid_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)\) and an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(called _Processing Grid_\)\. The user services are called _Processing Units_\. They may be identical \(making [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\) or different \(resulting in [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\)\. This architecture is used for:

- Highly scalable systems with relatively small datasets in which case the entire database contents are replicated in the memory of each node\. This works around the throughput and latency limits of a normal database\.
- Huge datasets, with each node owning a part of the total data\. This hacks around the storage capacity and latency limits of a database which may even be kept out of the loop, leaving the _Mesh_ as the only data storage\.


There are multiple instances of the same data in _Processing Units_\. Any change to the data in one unit must propagate to other units\. That can be done in several ways:

- Asynchronously, causing conflicts if the same data is changed elsewhere simultaneously\. 
- Synchronously, waiting for the propagation results and conflict resolution – a kind of distributed transaction which has poor latency\.
- The unit takes write ownership of the data before the write\. That is not good for latency as well, but it may be a good choice for an evenly distributed load if the _Mesh_ engine provides temporary locality of requests, i\.e\. it forwards requests that touch the same data to the same node\.


The choice of the strategy depends on your domain\.

The in\-memory data in the nodes is usually loaded from a _Persistent Database_ on initialization of the system and any change to the data is replicated asynchronously back to the _Persistent Database_, which serves as a means of fault recovery in the unlikely case the entire _Mesh_ goes down\.

</details>
### Summary

_Mesh_ is a layer of intercommunicating instances of an infrastructure component that makes a foundation for running custom services in a distributed environment\. This architecture is famous for its scalability and fault tolerance but is too complex to implement in\-house and may incur performance, administration and development overhead\.

