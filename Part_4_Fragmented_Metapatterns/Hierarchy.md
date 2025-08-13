## Hierarchy

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

_Command and conquer\._ Build a tree of responsibilities\.

<ins>Variants:</ins>

By structure:

- Polymorphic children,
- Functionally distinct children\.


By direction:

- Top\-Down Hierarchy / Orchestrator of Orchestrators / [Presentation\-Abstraction\-Control](https://en.wikipedia.org/wiki/Presentation–abstraction–control) \(PAC\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] / [Hierarchical Model\-View\-Controller](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#hierarchical-model-view-controller) \(HMVC\),
- Bottom\-Up Hierarchy / Bus of Buses / Network of Networks,
- In\-Depth Hierarchy / [Cell\-Based \(Microservice\) Architecture](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(WSO2 version\) / [Segmented Microservice Architecture](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md) / Services of Services / Clusters of Services \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\.


<ins>Structure:</ins> A tree of components\.

<ins>Type:</ins> Main or extension\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Very good in decoupling logic | Global use cases may be hard to debug |
| Supports multiple development teams and technologies | Poor latency for global use cases |
| Components may vary in qualities | Operational complexity |
| Low\-level components are easy to replace | Slow start of the project |


<ins>References:</ins> None good I know of\.

Though not applicable to every domain, hierarchical decomposition is arguably the best way to distribute responsibilities between components\. It limits the connections \(thus the number of interfaces and contracts to keep in mind\) of each component to its parent and a few children, allowing for the building of complex \(and even complicated\) systems in a simple way\. The hierarchical structure is very flexible as it features [multiple layers of indirection](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) \(and often polymorphism\), which makes addition, replacement, or [stubbing/mocking](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) of leaf components trivial\. It is also quite fault\-tolerant as individual subtrees operate independently\. 

This architecture is not ubiquitous because few domains are truly hierarchical\. Its high fragmentation results in increased latency and poor debugging experience\. Moreover, component interfaces should be designed beforehand and are hard to change\.

<details>
<summary>#### Performance</summary>

No kind of distributed hierarchy is latency\-friendly as many use cases involve several network hops\. The fewer layers of the hierarchy are involved in a task, the better its performance\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Hierarchy - speed.png" alt="Hierarchy - speed" width=100% align="middle"/>

Maintaining high throughput usually requires deploying multiple instances of the root component, which is not possible if it is stateful \(in [_control systems_](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\) and the state cannot be split into [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition)\. The following tricks may help unloading the root:

- _Aggregation_ \(first met in [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\): a node of a hierarchy collects reports from its children, aggregates them into a single package, and sends the aggregated data up to its parent\. This greatly reduces traffic to the root in large [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) networks\.
- _Delegation_ \(resembles strategy injection and batching for [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\): a node should try to handle all the low\-level details of communication with its children without consulting its parent node\. For a [control system](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) that means that its mid\-level nodes should implement control loops for the majority of incoming events\. For a [processing system](../Part_1_Foundations/Four_kinds_of_software.md#computational-single-run-user-input) that means that its mid\-level nodes should expose coarse\-grained interfaces to their parent\(s\) while translating each API method call into multiple calls to their child nodes\.
- _Direct communication channels_ \(previously described for [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\): if low\-level nodes need to exchange data, their communication should not always go through the higher\-level nodes\. Instead, they may negotiate a direct link \(open a socket\) that bypasses the root of the hierarchy\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Hierarchy - optimizations.png" alt="Hierarchy - optimizations" width=100% align="middle"/>

</details>
<details>
<summary>#### Dependencies</summary>

A parent node would usually define one \(for polymorphic children\) or more \(otherwise\) [_SPIs_](https://en.wikipedia.org/wiki/Service_provider_interface) for its child nodes to implement\. The interfaces reside on the parent side because low\-level nodes tend to be less stable \(new types of them are often added and old ones replaced\) therefore we don’t want our main business logic to depend on them\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Hierarchy_ <ins>fits</ins> with:

- _Large and huge projects\._ The natural division by both level of abstractness and subdomain allows for using smaller modules, ideally with intuitive interfaces\. The APIs for each team to learn are limited to just a few which their component interacts with directly\.
- _Systems of hardware devices\._ Real\-world [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) systems may use a hierarchy of controllers to benefit from autonomous decision\-making and data aggregation\.
- _Customization_\. The tree\-like structure provides opportunities for easy customization\. A medium\-sized hierarchical system may integrate hundreds of leaf types\.
- _Survivability_\. A distributed hierarchy retains limited functionality even if several of its nodes fail\.


_Hierarchy_ <ins>fails</ins> with:

- _Cohesive domains\._ Horizontal interactions \(those between nodes that belong to the same layer\) bloat interfaces as they have to pass through parent nodes\.
- _Quick start_\. Finding \(and verifying\) a good hierarchical domain model may be hard if at all possible\. Debugging an initial implementation will not be easy\.
- _Low latency_\. System\-wide scenarios involve many cross\-component interactions which are slow in distributed systems\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

_Hierarchy_:

- Can be applied to [_Orchestrator](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) or [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.


</details>
### Variants by structure \(may vary per node\)

_Hierarchy_ comes in various shapes as it is more of a design approach than a ready\-to\-use pattern:

<details>
<summary>#### Polymorphic children</summary>

All the managed child nodes expose the same interface and contract\. This tends to simplify the implementation of the parent node and resembles inheritance of OOD\.

Example: a fire alarm system may treat all of its fire sensors as identical devices, even though the real hardware comes from many manufacturers\.

</details>
<details>
<summary>#### Functionally distinct children</summary>

The managing node is aware of several kinds of children that vary in their APIs and contracts, just like with composition in OOD\.

Example: an intrusion alarm logic may need to discern between cat\-affected IR sensors and mostly cat\-proof glass break detectors\.

</details>
### Variants by direction

<details>
<summary>#### Top\-Down Hierarchy, Orchestrator of Orchestrators, Presentation\-Abstraction\-Control \(PAC\), Hierarchical Model\-View\-Controller \(HMVC\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Hierarchy - Top-down.png" alt="Hierarchy - Top-down" width=100% align="middle"/>

In the most common case _Hierarchy_ is applied to business logic to build a layered system which grows from a single generic high\-level root into a swarm of specialized low\-level pieces\. The most obvious applications are protocol parsers, decision trees, [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) \(e\.g\. a fire alarm system of a building\), and [modern automotive](https://semiengineering.com/managing-todays-advanced-vehicle-networks-design-challenges/) networks\. A marketplace that allows for customized search and marketing algorithms within each category of its goods may also be powered by a hierarchy of category\-specific services\.

[_Presentation\-Abstraction\-Control_](https://en.wikipedia.org/wiki/Presentation–abstraction–control) \(_PAC_\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] applies _Top\-Down Hierarchy_ to a user\-facing application, providing each of the resulting [_layered_](../Part_2_Basic_Metapatterns/Layers.md#layers) nodes with its own widget \(_presentation_\) on the UI screen \(which is the _presentation_ of the root node\)\. _Controls_ are responsible for inter\-node communication and integration logic, while domain logic and data reside in _abstractions_\.

[_Hierarchical Model\-View\-Controller_](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#hierarchical-model-view-controller) \(_HMVC_\) is similar, but its views access models directly, like in [_MVC_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine), and every model synchronizes with the global data\. This pattern [was used](https://web.archive.org/web/20060319064042/http://www.javaworld.com/javaworld/jw-09-2000/jw-0908-letters.html) in [rich clients](https://en.wikipedia.org/wiki/Rich_client)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/PAC.png" alt="PAC" width=100% align="middle"/>

</details>
<details>
<summary>#### Bottom\-Up Hierarchy, Bus of Buses, Network of Networks</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Hierarchy - Bottom-up.png" alt="Hierarchy - Bottom-up" width=100% align="middle"/>

Other cases require building a common base for intercommunication between several networks which vary in their protocols \(and maybe even their hardware\)\. The root of such a _Hierarchy_ is a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) generic and powerful enough to cover the needs of all the specialized networks which it interconnects\.

Example: [Automotive networks](https://www.mdpi.com/1424-8220/21/23/7917), integration of corporate networks, [the Internet](https://en.wikipedia.org/wiki/Internet_service_provider)\.

</details>
<details>
<summary>#### In\-Depth Hierarchy, Cell\-Based \(Microservice\) Architecture \(WSO2 version\), Segmented Microservice Architecture, Services of Services, Clusters of Services</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Cell-Based Architecture.png" alt="Cell-Based Architecture" width=100% align="middle"/>

When several [_services_](../Part_2_Basic_Metapatterns/Services.md#services) in a system grow large, in some cases it is possible to divide each of them into _subservices_\. Each group of the resulting subservices \(known as a [_Cell_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster), [_Domain_](https://www.uber.com/blog/microservice-architecture/) or _Cluster_ \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\) usually implements a _bounded context_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\. It is hidden behind its own [_Cell Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) and may even use its own [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\. Subservices of a _Cell_ may [_share a database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and may be deployed as a single unit\. This keeps the system’s integration complexity \(the length of its APIs and the number of deployable units\) reasonable while still scaling development among many teams, each owning a service\. If each instance of a _Cell_ owns a [_shard_](../Part_2_Basic_Metapatterns/Shards.md#shards) of its database, the system [becomes more stable](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) as there is no single point of failure \(except for the [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) called _Cell Router_\)\. Another benefit is that _Cells_ can be deployed to regional data centers to improve locality for users of the system\. However, that will likely cause data synchronization traffic between the data centers\.

The [_Cell\-Based Architecture_](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \([_Segmented Microservice Architecture_](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md)\) may be seen as a combination of an _Orchestrator of Orchestrators_ and a _Bus of Buses_ where the subservices are leaf nodes of both _hierarchies_ while the [_API Gateways_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) of the _Cells_ are their internal nodes\.

Uber [compacted](https://www.uber.com/blog/microservice-architecture/) 2200 [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) into 70 _Cells_ arranged in [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\-style [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) called [_Domain\-Oriented Microservice Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#domainoriented-microservice-architecture-doma)\.

</details>
### Evolutions

- The upper component of a _Top\-Down Hierarchy_ can be split into [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Hierarchy - 1.png" alt="Hierarchy - 1" width=100% align="middle"/>

### Summary

_Hierarchy_ fits a project of any size as it evenly distributes complexity among the system’s many components\. However, it is not without drawbacks in performance, debuggability, and operational complexity\. Moreover, very few domains allow for seamless application of this architecture\.

