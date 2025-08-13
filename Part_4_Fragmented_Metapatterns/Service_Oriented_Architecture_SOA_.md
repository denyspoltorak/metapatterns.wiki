## Service\-Oriented Architecture \(SOA\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Service-Oriented Architecture.png" alt="Service-Oriented Architecture" width=100% align="middle"/>

_The whole is equal to the sum of the parts\._ Distributed [Object\-Oriented Design](https://en.wikipedia.org/wiki/Object-oriented_design)\.

<ins>Known as:</ins> Service\-Oriented Architecture \(SOA\), [Segmented Architecture](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-layered-segmented.md)\.

<ins>Variants:</ins>

- Distributed Monolith,
- Enterprise SOA,
- [Domain\-Oriented Microservice Architecture](https://www.uber.com/blog/microservice-architecture/) \(DOMA\),
- \(misapplied\) Automotive SOA,
- [Nanoservices](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22)\.


<ins>Structure:</ins> Usually three layers of services where each service can access any other service in its own or lower layers\.

<ins>Type:</ins> Main, derived from [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Supports huge codebases | Very hard to debug |
| Multiple development teams and technologies | Hard to test as there are many dependencies |
| Forces may vary between the components | Very poor latency |
| Deployment to dedicated hardware | Very high DevOps complexity |
| Fine\-grained scaling | The teams are highly interdependent |


<ins>References:</ins> \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] has a chapter on Orchestration\-Driven \(Enterprise\) Service\-Oriented Architecture\. \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] mentions Distributed Monolith\. There is also much \(though somewhat conflicting\) content over the Web\.

_Service\-Oriented Architecture_ looks like the application of modular or object\-oriented design followed by distribution of the resulting components over a network\. The system usually contains three \(rarely four\) [_layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) of [_services_](../Part_2_Basic_Metapatterns/Services.md#services) where every service has access to all the services below it \(and sometimes some within its own layer\)\. The services stay small, but as their number grows it becomes hard to keep in mind all the API methods and contracts available which a high\-level component might use\. Another issue originates from the idea of reusable components – multiple applications, written for different clients with varied workflows, require the same service to behave in \(subtly\) different ways, either causing its API to bloat or else impairing its usability \(which means that a new customized duplicate service will likely be added to the system\)\. Use cases are slow because there is much interservice communication over the network\. Teams are interdependent as any use case involves many services, each owned by a different team\. Testability is poor because there are too many moving \(and being independently updated\!\) parts\. The foundational idea of service reuse failed in practice, but its child architecture, _SOA_, still survives in historical environments\.

Even though _SOA_ fell from grace and is rarely seen in modern projects, it may soon be resurrected by low\-code and no\-code frameworks for serverless systems \(e\.g\. [_Nanoservices_](../Part_2_Basic_Metapatterns/Services.md#single-function-faas-nanoservices)\) – it has everything ready: code reuse, granular deployment, and elastic scaling\.

<details>
<summary>#### Performance</summary>

_SOA_ is remarkable for its poor latency which results from extensive communication between its distributed components\. There is hardly any way to help that as processing a request usually involves many services from all the layers\.

Nevertheless, the pattern allows for good throughput as its stateless components can be scaled individually, leaving the system’s scalability to be limited only by its databases, [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) … and funding\.

</details>
<details>
<summary>#### Dependencies</summary>

Each service of each layer depends on everything it uses\. As a result, development of a low\-level \(utility\) component may be paralyzed because too many services already use it, thus no changes are welcome\. Hence, the team writes a new version of their utility as a new service, which defeats the very idea of component reuse that _SOA_ was based on\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Service-Oriented Architecture.png" alt="Service-Oriented Architecture" width=88% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Service\-Oriented Architecture_ <ins>is useful</ins> in:

- _Huge projects\._ Many teams can be employed, each handling a moderate amount of code\. However, dependencies between the teams and the combined length of the APIs in the system may [stall the development](https://goomics.net/374) anyway\.
- _A system of specialized hardware devices\._ If there is a lot of different hardware interacting in complex ways, the system may naturally fit the description of _SOA_\. Don’t fight this kind of [Conway’s law](https://en.wikipedia.org/wiki/Conway%27s_law)\.


_Service\-Oriented Architecture_ <ins>hurts</ins>:

- _Fast\-paced projects\._ Any feature requires coordination of multiple teams, which is hard to achieve in practice\.
- _Latency\-sensitive domains_\. Over\-distribution means too much messaging causing too high latency\.
- _High availability systems_\. Components may fail\. A failure of a lower\-level component is going to stall a large part of the system because every low\-level component is used by many higher\-level services\.
- _Safety\-critical systems with frequent updates_\. _SOA_ is hard to test comprehensively\. Either all the components must be certified with a strict standard and an exhaustive test suite or any single component update requires re\-testing the entire system\.


</details>
<details>
<summary>#### Relations</summary>

_Service\-Oriented Architecture_:

- Is a stack of [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) each of which is divided into [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.
- Is often extended with an [_Enterprise Service Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) \(a kind of [_orchestrating](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\) and one or more [_Shared Databases_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture)\.


</details>
### Variants

This architecture was hyped at the time when enterprises were expanding by acquiring smaller companies and conjoining their IT systems\. The resulting merged systems were still heterogeneous and the development experience unpleasant, which inclined popular opinion towards the then novel notion of [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices)\. As nearly everybody has turned from merging existing systems to failing to apply _Microservices_ in practice, the chance to find a pure greenfield _SOA_ project in the wild is quite low\. Many systems which are marketed as _SOA_ are strongly modified:

<details>
<summary>#### Distributed Monolith</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Distributed Monolith.png" alt="Distributed Monolith" width=100% align="middle"/>

If a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) gets too complex and resource\-hungry, the most simple & stupid way out of the trouble is to deploy each of its component modules to separate, dedicated hardware\. The resulting services still communicate synchronously and are subject to domino effect on failure\. Such an architecture may be seen as a \(hopefully\) intermediate structure in transition to more independent and stable event\-driven [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) \(or [_Cells_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services)\)\.

</details>
<details>
<summary>#### Enterprise SOA</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Enterprise SOA.png" alt="Enterprise SOA" width=100% align="middle"/>

Multiple systems of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), each featuring an [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) and sometimes a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture), are integrated, resulting in new cross\-connections\. Much of the orchestration logic is removed from the _API Gateways_ and reimplemented in an [_orchestrating](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) called [_Enterprise Service Bus_ \(_ESB_\)](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\. This option allows for fast and only moderately intrusive integration \(as no changes to the services, which implement the mass of the business logic, are required\), but the single [orchestrating](../Part_1_Foundations/Arranging_communication.md#orchestration) component \(_ESB_\) often becomes the bottleneck for future development of the system due to its size and complexity\. It is likely that if the orchestration were encapsulated in the individual _API Gateways_, the system would be easier to deal with \(making what is now [marketed by WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) as [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services)\)\.

The layers of _SOA_ are:

- _Business Process_ \(_Task_\) – the definitions of use cases for a single business department, similar to the _API Gateways_ layer of [_BFF_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.
- _Services_ \(_Enterprise_, _Entity_\) – the implementation of the business logic of a subdomain, to be used by the _tasks_\.
- _Components_ \(_Application_ & _Infrastructure_, _Utility_\) – external libraries and in\-house utilities that are designed for shared use by the _services_ layer\.


</details>
<details>
<summary>#### Domain\-Oriented Microservice Architecture \(DOMA\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/DOMA.png" alt="DOMA" width=96% align="middle"/>

A huge business may build _SOA_ of [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) \(called _Domains_\) instead of plain [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\. That greatly simplifies:

- administration \(by reducing the number of components at the system level – Uber [packed](https://www.uber.com/blog/microservice-architecture/) 2200 [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) into 70 _Domains_\),
- refactoring of individual subsystems \(which are isolated behind [_Cell Gateways_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\),
- development of business logic \(as programmers need to learn much fewer interfaces of components they rely on\)\.


Uber’s _DOMA_ also [makes heavy use](https://www.uber.com/blog/microservice-architecture/) of [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) which programmers from a client service team develop for the services they rely on\. That allows for cross\-_Domain_ customization \(injection of business logic from another _Cell_\) of a service’s behavior without making \(slow\) interservice calls\.

</details>
<details>
<summary>#### \(misapplied\) Automotive SOA</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/SOA - AUTOSAR.png" alt="SOA - AUTOSAR" width=100% align="middle"/>

_Automotive_ architectures are marketed as _SOA_, but the old [_AUTOSAR Classic_](../Part_5_Implementation_Metapatterns/Microkernel.md#autosar-classic-platform) looks more like [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) \(which indeed is similar to a 2\-layered _SOA_ with an [_ESB_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\) while the newer system diagrams resemble a [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\. Therefore, they are addressed in the corresponding chapters\.

</details>
<details>
<summary>#### Nanoservices</summary>

It seems that some proponents of [_Nanoservices_](../Part_2_Basic_Metapatterns/Services.md#single-function-faas-nanoservices) [take them](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) for a novel version of _SOA_ – with the old good promise of reusable components\. However, as that promise was failing miserably ever since the ancient days of OOP, it is no surprise that [in practice](https://increment.com/software-architecture/the-rise-of-nanoservices/) _Nanoservices_ are used instead to build [_Pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) with little to no reuse\.

</details>
### Evolutions

_SOA_ suffers from excessive reuse and fragmentation\. To fix that, first and foremost, each service of the _components_ \(_utility_\) layer should be duplicated:

- Into every _service_ that uses it, giving the developers who write the business logic full control of all the code that they use\. Now they have several projects to support on their own \(instead of asking other teams to make changes to their components\)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/SOA - 1.png" alt="SOA - 1" width=100% align="middle"/>

- Or into [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] if you employ a [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh), resulting in much fewer network hops \(thus lower latency\) in request processing, but retaining the inter\-team dependencies\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/SOA - 2.png" alt="SOA - 2" width=100% align="middle"/>

That removes the largest and most obvious part of the fragmentation, making the [_ESB_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) \(if you use one\) [_orchestrate_](../Part_1_Foundations/Arranging_communication.md#orchestration) only the _entity_ layer\.

Afterwards you may deal with the remaining orchestration\. The idea is to move the orchestration logic from the _ESB_ to an explicit _layer_ of [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator):

- Either a monolithic _Orchestrator_ over all the services\.
- Or [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) with an _Orchestrator_ per client type \(department of an enterprise\) if each client uses most of the services\.
- Or go for [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) with an _Orchestrator_ per subdomain if your clients are subdomain\-bound\.
- Or a combination of the above\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/SOA - 3.png" alt="SOA - 3" width=100% align="middle"/>

Still another step is unbundling the [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), which supports multiple protocols via [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository):

- If you have a [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh), an _Adapter_ may be put to a [_Sidecar_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\.
- Otherwise there is an option of a [_hierarchical Middleware_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#bottomup-hierarchy-bus-of-buses-network-of-networks) \(_Bus of Buses_\) if closely related components share protocols\.


Still, the evolution of [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) may not bring any real benefit except for removing the [_ESB_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) altogether, which may not be that bad after all when it is not misused\.

In any case, many of the evolutions will likely be very expensive, thus it makes sense to conduct some of them gradually via a kind of [strangler fig approach](https://martinfowler.com/bliki/StranglerFigApplication.html)\. Or let the architecture live and die as it is\.

### Summary

_Service\-Oriented Architecture_ divides each of the _integration_, _domain_, and _utility_ layers into shared services\. The extensive fragmentation and reuse degrade performance and speed of development\. Nevertheless, huge projects are known to survive with this architecture\.

