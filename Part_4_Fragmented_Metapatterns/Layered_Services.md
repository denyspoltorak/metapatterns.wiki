## Layered Services

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Layered Services.png" alt="Layered Services" width=100% align="middle"/>

_Cut the cake\._ Divide each service into layers\.

<ins>Variants:</ins> 

- [Orchestrated](../Part_1_Foundations/Arranging_communication.md#orchestration) Three\-Layered Services,
- \(_Pipelined_\) [Choreographed](../Part_1_Foundations/Arranging_communication.md#choreography) Two\-Layered Services,
- \(_Pipelined_\) Command Query Responsibility Segregation \(CQRS\) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\.


<ins>Structure:</ins> Subdomain services divided into layers\.

<ins>Type:</ins> Implementation of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) or [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), correspondingly\.

_Layered Services_ is an umbrella architecture for common implementations of systems of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\. It does not introduce any special features as layers are completely encapsulated by the service which they belong to\. Still, as the services may communicate at different layers, there are a couple of things to learn by exploring the subject matter\.

<details>
<summary>#### Performance</summary>

_Layered Services_ are similar to [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) performance\-wise: use cases that involve a single service are the fastest, those that need to synchronize states of multiple services are the slowest\.

Remarkable features of _Layered Services_ include:

- Independent scaling of layers of the services\. It is common to have multiple [instances](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) \(with the number varying from service to service and changing dynamically under load\) of the layers that contain business logic while the corresponding data layers \(databases\) are limited to a single instance\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layered Services - sharding.png" alt="Layered Services - sharding" width=100% align="middle"/>

- The option to establish additional communication channels between lower layers in order to drive [_CQRS_](#command-query-responsibility-segregation-cqrs) databases \([read/write replicas](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#readonly-replica) of the same database\) or [_CQRS Views_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \(cached subsets of data from other services\) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layered Services - channels.png" alt="Layered Services - channels" width=100% align="middle"/>

</details>
### Variants

_Layered Services_ vary in the number of [layers](../Part_2_Basic_Metapatterns/Layers.md#layers) and in the layer through which the [services](../Part_2_Basic_Metapatterns/Services.md#services) communicate:

### Orchestrated Three\-Layered Services 

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Three-Layered Services.png" alt="Three-Layered Services" width=100% align="middle"/>

Probably the most common backend architecture has [three layers](../Part_2_Basic_Metapatterns/Layers.md#domaindriven-design-ddd-layers): _application_, _domain_, and _infrastructure_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\. The application layer [_orchestrates_](../Part_1_Foundations/Arranging_communication.md#orchestration) the domain layer\.

If such an architecture is divided into [services](../Part_2_Basic_Metapatterns/Services.md#services), each of them receives a part of every layer, including application, which means that now there are as many _Orchestrators_ as services\. Each _Orchestrator_ implements the API of its service by integrating \(calling or messaging into\) the domain layer of its service and APIs of other services, which makes all the _Orchestrators_ interdependent:

<details>
<summary>#### Dependencies</summary>

The upper \(application\) layer of each service orchestrates both its middle \(domain\) layer and the upper layers of other services, resulting in [mutual orchestration and interdependencies](../Part_1_Foundations/Arranging_communication.md#mutual-orchestration)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Communication/Mutual Orchestration - 4.png" alt="Mutual Orchestration - 4" width=100% align="middle"/>

The good thing is that the majority of the code belongs to the domain layer which depends only on its databases\. The bad thing is that changes in the application of one service may affect the application layers of all of the other services\.

</details>
<details>
<summary>#### Relations</summary>

_Three\-layered services_:

- Implement [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.
- Are derived from [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.
- Have multiple [_Integration \(sub\)Services_](../Part_3_Extension_Metapatterns/Orchestrator.md#integration-microservice-application-service) \([_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\.


</details>
<details>
<summary>#### Evolutions</summary>

_Orchestrated Layered Services_ may become coupled, which is resolved either by merging their layers:

- A part of or the whole application layer can be merged into a shared [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.
- Some or all the _databases_ can be united into a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) or shared as [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered Services - 1.png" alt="Three-Layered Services - 1" width=100% align="middle"/>

or by building derived datasets:

- A [_CQRS View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] inside a service aggregates any events from other services which its owner is interested in\.
- A dedicated [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] captures the whole system’s state by subscribing to events from all the services\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered Services - 2.png" alt="Three-Layered Services - 2" width=100% align="middle"/>

If the services become too large:

- The middle layer can be split into [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered Services - 3.png" alt="Three-Layered Services - 3" width=100% align="middle"/>

</details>
### Choreographed Two\-Layered Services

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Two-Layered Services.png" alt="Two-Layered Services" width=99% align="middle"/>

If there is no [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration), there is no role for the _application_ layer\. [_Choreographed_](../Part_1_Foundations/Arranging_communication.md#choreography) systems are made up of services that implement individual steps of request processing\. The sequence of actions \(_integration logic_\) which three\-layered systems put in the [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) now moves to the graph of _event channels_ between the services\. This means that with choreography the high\-level part of the business logic \(use cases\) exists outside of the code of the constituent services\.

<details>
<summary>#### Dependencies</summary>

Dependencies are identical to those of a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) or [_choreographed](../Part_1_Foundations/Arranging_communication.md#choreography) [Services_](../Part_2_Basic_Metapatterns/Services.md#services) except that each service also depends on its database\.

</details>
<details>
<summary>#### Relations</summary>

_Two\-layered services_:

- Implement [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.
- Are derived from [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.


</details>
<details>
<summary>#### Evolutions</summary>

If _Choreographed Layered Services_ become coupled:

- The _business logic_ of two or more services can be merged together, resulting in [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.
- Some databases can be united into a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) or shared as [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered Services - 1.png" alt="Two-Layered Services - 1" width=100% align="middle"/>

[_CQRS Views_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] or [_Query Services_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] are also an option:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered Services - 2.png" alt="Two-Layered Services - 2" width=100% align="middle"/>

An overgrown service can be:

- Split in two


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered Services - 3.png" alt="Two-Layered Services - 3" width=100% align="middle"/>

</details>
### Command Query Responsibility Segregation \(CQRS\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/CQRS.png" alt="CQRS" width=100% align="middle"/>

_Command Query Responsibility Segregation_ \(_CQRS_\) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] is, essentially, the division of a [layered](../Part_2_Basic_Metapatterns/Layers.md#layers) application or a service into two \(rarely more\) [services](../Part_2_Basic_Metapatterns/Services.md#services), one of which is responsible for write access \(handling _commands_\) to the domain data while the other\(s\) deal with read access \(_queries_\), thus [creating](../Part_6_Analytics/Comparison_of_architectural_patterns.md#pipelines-in-architectural-patterns) a data [_pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) \(see the diagram below\)\. Such an architecture makes sense when the write and read operations don’t rely on a common vision \(_model_\) of the domain, for example, writes are individual changes \([_OLTP_](https://en.wikipedia.org/wiki/Online_transaction_processing)\) that require cross\-checks and validation of input while reads show aggregated data \([_OLAP_](https://en.wikipedia.org/wiki/Online_analytical_processing)\) and may take long time to complete \(meaning that [_forces_](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#forces-asynchronicity-and-distribution) for the read and write paths differ\)\. If there is nothing to share in the code, why not separate the implementations?

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/CQRS - pipeline view.png" alt="CQRS - pipeline view" width=100% align="middle"/>

This separation brings in the pros and cons of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services): commands and queries may differ in technologies \(including database schemas or even types\), forces, and teams at the expense of [consistency](https://en.wikipedia.org/wiki/Eventual_consistency) \(database replication delay\) and increasing the system’s complexity\. In addition, for read\-heavy applications the read database\(s\) is easy to scale\.

_CQRS_ has several variations:

- The database may be shared, commands and queries may use dedicated databases, or the read service may maintain a [_Memory Image_](https://martinfowler.com/bliki/MemoryImage.html) / [_Materialized View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#memory-image-materialized-view) \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] fed by events from the write service \(as in other kinds of _Layered Services_\)\.
- Data [replication](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) may be implemented as a [_pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) between the databases \(based on nightly snapshots or [log\-based replication](https://www.dremio.com/wiki/log-based-replication/)\) or a [direct event feed](https://martinfowler.com/bliki/EagerReadDerivation.html) from the OLTP code to the OLAP database\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/CQRS - subtypes.png" alt="CQRS - subtypes" width=100% align="middle"/>

It is noteworthy that while ordinary _Layered Services_ usually communicate through their upper\-level components that drive use cases, a _CQRS_ system is held together by spreading data changes through its lowest layer\.

Examples: Martin Fowler has a [short article](https://martinfowler.com/bliki/CQRS.html) and Microsoft a [longer one](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)\.

<details>
<summary>#### Dependencies</summary>

Each backend depends on its database \(its technology and schema\)\. The OLTP to OLAP data replication requires an additional dependency that corresponds to the way the replication is implemented:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/CQRS.png" alt="CQRS" width=100% align="middle"/>

</details>
<details>
<summary>#### Relations</summary>

_CQRS_:

- Implements [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) \(a whole _system_ or a single [_service_](../Part_2_Basic_Metapatterns/Services.md#services)\)\.
- Is derived from [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.
- Is a development of [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.


</details>
<details>
<summary>#### Evolutions</summary>

- You will usually need a [_Reverse Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) or an [_API Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#api-gateway) to segregate commands from queries\.
- If the commands and queries become intermixed, the business logic can be merged together but the databases are left separate, resulting in [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.
- Both read and write backends can be split into [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) \(yielding [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\)\.
- Applying [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) may further improve performance\.
- Multiple schemas or even kinds of OLAP databases can be used simultaneously \([_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/CQRS.png" alt="CQRS" width=100% align="middle"/>

</details>
### Summary

_Layered Services_ is an umbrella pattern that conjoins:

- _Three\-Layered Services_ where each service [_orchestrates_](../Part_1_Foundations/Arranging_communication.md#orchestration) other services\.
- _Two\-Layered Services_ that form a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.
- _CQRS_ that separates read and write request processing paths\.


