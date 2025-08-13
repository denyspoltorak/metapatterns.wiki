## Shared Repository

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Shared Repository.png" alt="Shared Repository" width=100% align="middle"/>

_Knowledge itself is power\._ Sharing data is simple \(& stupid\)\.

<ins>Known as:</ins> Shared Repository \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\]\.

<ins>Aspects:</ins>

- Data storage,
- Data consistency,
- Data change notifications\.


<ins>Variants:</ins> 

- Shared Database \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] / [Integration Database](https://martinfowler.com/bliki/IntegrationDatabase.html) / Data Domain \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] / Database of Service\-Based Architecture \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], 
- [Blackboard](https://hillside.net/plop/plop97/Proceedings/lalanda.pdf) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\],
- Data Grid of [Space\-Based Architecture](https://en.wikipedia.org/wiki/Space-based_architecture) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Replicated Cache \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] / Distributed Cache, 
- Shared Memory,
- Shared File System,
- \(with a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\) Persistent Event Log / Shared Event Store,
- \(inexact\) Stamp Coupling \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]\.


<ins>Structure:</ins> A layer of data shared among higher\-level components\.

<ins>Type:</ins> Extension for [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) or [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Supports domains with coupled data | A single point of failure |
| Implements data access and synchronization \(consistency\) concerns | All the services depend on the schema of the shared data |
| Helps saving on hardware, licenses, traffic, and administration | A single database technology may not fit the needs of all the services equally well |
| Quick start for a project | Limits scalability |


<ins>References:</ins> \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] is all about databases; \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] has chapters on _Service\-Based Architecture_ and _Space\-Based Architecture_; \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] deals with _Shared Event Store\._

A _Shared Repository_ builds communication in the system around its data, which is natural for [data\-centric domains](../Part_1_Foundations/Arranging_communication.md#shared-data) and multiple [instances of a stateless service](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) and may often simplify development of a system of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) that need to exchange data\. It covers the following concerns:

- Storage of the entire domain data\.
- Keeping the data self\-consistent by providing atomic transactions for use by the application code\.
- Communication between the services \(if the repository supports notifications on data change\)\.


The drawbacks are extensive coupling \(it’s hard to alter a thing which is used in many places throughout the entire system\) and limited scalability \(even distributed databases struggle against distributed locks and the need to keep their nodes’ data in sync\)\.

<details>
<summary>#### Performance</summary>

A shared database with consistency guarantees \([ACID](https://en.wikipedia.org/wiki/ACID)\) is likely to lower the total resource consumption compared to one database per service \(as the services don’t need to implement and keep updated [_CQRS views_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] of other services’ data\) but it increases latency and it may become the system’s performance bottleneck\. Moreover, by using a shared database services lose the ability to choose the database technologies which best fit their tasks and data\.

Another danger lies with locking records inside the database\. Different services may use different order of tables in transactions, hitting deadlocks in the database engine which show up as transaction timeouts\.

Non\-transactional distributed databases may be very fast when colocated with the services \(see [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture)\) but the resource consumption becomes very high because of the associated data duplication \(as every instance of each service gets a copy of the entire dataset\) and simultaneous writes may corrupt the data \(cause inconsistencies or merge conflicts\)\.

</details>
<details>
<summary>#### Dependencies</summary>

Normally, every service depends on the repository\. If the repository does not provide notifications on changes to the data, the services may need to communicate directly, in which case they will also depend on each other through [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography) or _mutual [orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-1.png" alt="SharedRepository-1" width=100% align="middle"/>

The dependency on repository technology and a data schema is dangerous for long\-running projects as both of them may need to change sooner or later\. Decoupling the code from the data storage is done with [yet another layer of indirection](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) which is called a [_Database Abstraction Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(_DAL_\), a _Database Access Layer_ \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\], or a _Data Mapper_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\]\. The DAL, which translates between the data schema and database’s API on one side and the business logic’s SPI on the other side, may reside inside each service or wrap the database:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-2.png" alt="SharedRepository-2" width=100% align="middle"/>

Still, the DAL does not remove shared dependencies and only adds some flexibility\. It seems that there is a peculiar kind of coupling through shared components: if one of the services needs to change the database schema or technology to better suit its needs, it is unable to do so because other components rely on \(and exploit\) the old schema and technology\. Even deploying a second database, private to the service, is often not an option, as there is no convenient way to keep the databases in sync\.

</details>
<details>
<summary>#### Applicability</summary>

_Shared Repository_ is <ins>good</ins> for:

- _Data\-centric domains\._ If most of your domain’s data is used in every subdomain, keeping any part of it private to a single service will be a pain in the system design\. Examples include a [ticket reservation system](../Part_1_Foundations/Arranging_communication.md#shared-data) and even the minesweeper game\.
- _A scalable service\._ When you run several [instances](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of a service, like in [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices), the instances are likely to be identical and stateless, with the service’s data pushed out to a database shared among the instances\.
- _Huge datasets_\. Sometimes you may need to deal with a lot of data\. It is unwise \(meaning expensive\) to stream and replicate it between your services just for the sake of ensuring their isolation\. Share it instead\. If the data does not fit in an ordinary database, some kind of [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) \(which [was invented to this end](https://en.wikipedia.org/wiki/Space-based_architecture#History)\) may become your friend\.
- _Quick simple projects\._ Don’t over\-engineer if the project won’t live long enough to benefit from its flexibility\. You may also save a buck or two on the storage\.


_Shared Repository_ is <ins>bad</ins> for:

- _Quickly evolving, complex projects\._ As everything changes, you just cannot devise a stable schema, while every change of the database schema breaks all the services\.
- _Varied forces and algorithms_\. Different services may require different kinds of databases to work efficiently\.
- _Big data with random writes_\. Your data does not fit on a single server\. If you want to avoid write conflicts, you must keep all the database nodes synchronized, which kills performance\. If you let them all broadcast their changes asynchronously, you get collisions\. You may want to first decouple and [_shard_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) the data as much as possible, and then turn your attention to esoteric databases, specialized caches, and even tailor\-made [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) to get out of the trouble\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Shared Repository.png" alt="Shared Repository" width=100% align="middle"/>

_Shared Repository_:

- Extends [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), or occasionally [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Is a part of a [persistent _Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#persistent-event-log-shared-event-store) or [_Nanoservices_](../Part_2_Basic_Metapatterns/Pipeline.md#function-as-a-service-faas-nanoservices-pipelined)\.
- Is [closely related](https://itnext.io/a-practical-guide-to-modular-monoliths-with-net-59da23c01137) to [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.
- May be implemented by a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\.


</details>
### Variants

_Shared Repository_ is a sibling of [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\. While a _Middleware_ assists direct communication between services \(_shared\-nothing_ messaging\), a _Shared Repository_ grants them indirect communication through access to an external state \(similar to _shared memory_\) which usually stores all the data for the domain\.

A _Shared Repository_ may provide a generic interface \(e\.g\. SQL\) or a custom API \(with a domain\-aware [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) / [_ORM_](https://en.wikipedia.org/wiki/Object–relational_mapping) for the database\)\. The _repository_ can be anything ranging from a trivial OS file system or a memory block accessible from all the components to an ordinary database to a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based, distributed [_tuple space_](https://en.wikipedia.org/wiki/Tuple_space):

<details>
<summary>#### Shared Database, Integration Database, Data Domain, Database of Service\-Based Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Shared Database.png" alt="Shared Database" width=93% align="middle"/>

_Shared Database_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\], [_Integration Database](https://martinfowler.com/bliki/IntegrationDatabase.html),_ or _Data Domain_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] is a single database available to several [services](../Part_2_Basic_Metapatterns/Services.md#services)\. The services may subscribe to data change triggers in the database itself or notify each other directly about domain events\. The latter is often the case with [_Service\-Based Architecture_](../Part_2_Basic_Metapatterns/Services.md#servicebased-architecture) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] which consists of large services dedicated to subdomains\.

</details>
<details>
<summary>#### Blackboard</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png" alt="Blackboard" width=100% align="middle"/>

[_Blackboard_](https://hillside.net/plop/plop97/Proceedings/lalanda.pdf) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] was used for non\-deterministic calculations where several algorithms were concurring and collaborating to gradually build a solution from incomplete inputs\. The _control_ \([_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) component schedules the work of several _knowledge sources_ \([_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\) which encapsulate algorithms for processing the data stored in the _blackboard_ \(_Shared Repository_\)\. This approach has likely been superseded by convolutional neural networks\.

Examples: several use cases are [mentioned on Wikipedia](https://en.wikipedia.org/wiki/Blackboard_system)\.

</details>
<details>
<summary>#### Data Grid of Space\-Based Architecture \(SBA\), Replicated Cache, Distributed Cache</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Data Grid.png" alt="Data Grid" width=100% align="middle"/>

The [_Space\-Based Architecture_](https://en.wikipedia.org/wiki/Space-based_architecture) \(_SBA_\) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) \(a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) with at least one [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) per service instance\) which also implements an in\-memory [_tuple space_](https://en.wikipedia.org/wiki/Tuple_space) \(shared dictionary\)\. Although it does not provide a full\-featured database interface it has very good performance, elasticity, and fault tolerance, while some implementations allow for dealing with datasets which are much larger than anything digestible by ordinary databases\. Its drawbacks include write collisions and high operating costs \(huge traffic for data replication and lots of RAM to store the replicas\)\.

The main components of the architecture are:

- _Processing Units_ – the [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) with the business logic\. There may be one class of _Processing Units_, making _SBA_ look like [_Pool_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) \([_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\), or multiple classes, in which case the architecture becomes similar to [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) with a _Shared Database_\.
- _Data Grid_ \(_Replicated Cache_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]\) – a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based in\-memory database\. Each node of the _Data Grid_ is co\-located with a single instance of a _Processing Unit_, providing the latter with very fast access to the data\. Changes to the data are replicated across the grid by its virtual _Data Replication Engine_ which is usually implemented by every node of the grid\.
- _Persistent Database_ – an external database which the _Data Grid_ replicates \(caches\)\. Its schema is encapsulated in the _Readers_ and _Writers_\.
- _Data Readers_ – components that read any data unavailable in the _Data Grid_ from the _Persistent Database_\. Most cases see _Readers_ employed upon starting the system to upload the entire contents of the database into the memory of the nodes\.
- _Data Writers_ – components that replicate the changes done in the _Data Grid_ to the persistent storage to assure that no updates are lost if the system is shut down\. There can be a pair of _Reader_ and _Writer_ per class of _Processing Units_ \(subdomain\) or a global pair that processes all read and write requests\.


_SBA_ provides nearly perfect scalability \(high read and write throughput as all the data is [cached](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#database-cache-cacheaside)\) and elasticity \(new instances of _Processing Units_ are created and initialized very quickly as they copy their data from already running units with no need to access the _Persistent Database_\)\. Though for smaller datasets the entire database is [replicated](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) to every node of the grid \(_Replicated Cache_ mode\), _Space\-Based Architecture_ also allows the processing of datasets that don’t fit into the memory of a single node by assigning each node a [_shard_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) of the dataset \(_Distributed Cache_ mode\)\.

The drawbacks of this architecture include:

- Structural and operational complexity\.
- Very basic dictionary\-like interface of the _tuple space_ \(no joins or other complex operations\)\.
- High traffic for data replication among the nodes\.
- Data collisions if multiple clients change the same piece of data simultaneously\.


</details>
<details>
<summary>#### Shared Memory</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Shared memory.png" alt="Shared memory" width=100% align="middle"/>

Several actors \(processes, modules, device drivers\) communicate through one or more mutually accessible data structures \(arrays, trees, or dictionaries\)\. Accessing a shared object may require some kind of synchronization \(e\.g\. taking a _mutex_\) or employ [_atomic variables_](https://codescoddler.medium.com/concurrency-made-simple-the-role-of-atomic-variables-8327b9b35023)\. Notwithstanding that communication via _shared memory_ is the archenemy of \([_shared\-nothing_](https://www.scylladb.com/glossary/shared-nothing-architecture/)\) messaging it is actually used to implement messaging: high\-load multi\-process systems \(web browsers and high\-frequency trading\) rely on shared memory _mailboxes_ for messaging between their [constituent processes](../Part_2_Basic_Metapatterns/Services.md#multiple-processes)\.

</details>
<details>
<summary>#### Shared File System</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Shared files.png" alt="Shared files" width=100% align="middle"/>

As a file system is a kind of shared dictionary, writing and reading files can be used to transfer data between applications\. A [data processing](../Part_1_Foundations/Four_kinds_of_software.md#streaming-continuous-raw-data-input) [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) which stores intermediate results in files benefits from the ability to restart its calculation from the last successful step because files are persistent \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\.

</details>
<details>
<summary>#### Persistent Event Log, Shared Event Store</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Shared Database - Event Log.png" alt="Shared Database - Event Log" width=95% align="middle"/>

A database which stores events \(_event log_ for interservice events, _event store_ for internal state changes\) can be used as a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware): an event producer writes its events to a topic in the repository while event consumers get notified as soon as a new record appears\.

More details are [available](../Part_3_Extension_Metapatterns/Combined_Component.md#persistent-event-log-shared-event-store) in the _Combined Component_ chapter\.

</details>
<details>
<summary>#### \(inexact\) Stamp Coupling</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Stamp Coupling.png" alt="Stamp Coupling" width=96% align="middle"/>

_Stamp Coupling_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] happens when a single data structure passes through an entire [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), with separate fields of the data structure targeting individual processing steps\.

A [_choreographed_](../Part_1_Foundations/Arranging_communication.md#choreography) system with no shared databases does not provide any way to aggregate the data spread over its multiple services\. If we need to collect everything known about a user or purchase, we pass a query message through the system, and every service appends to it whatever it knows of the subject \(just like post offices add their _stamps_ to a letter\)\. The unified message becomes a kind of virtual \(temporary\) _Shared Repository_ which the services \(_Content Enrichers_ according to \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\]\) write to\. This also manifests in the dependencies: all the services [depend on the format of the query message](../Part_1_Foundations/Arranging_communication.md#dependencies-1) as they would on the schema of a _Shared Repository_, instead of depending on each other, as is usual with _Pipelines_\.

</details>
### Evolutions

Once a database appears, it is unlikely to go away\. I see the following evolutions to improve performance of the data layer:

- [Shard](../Part_2_Basic_Metapatterns/Shards.md#shards) the database\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Shared Database_ Shard.png" alt="Shared Database: Shard" width=100% align="middle"/>

- Use [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) for dynamic scalability\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Shared Database to Space-Based Architecture.png" alt="Shared Database to Space-Based Architecture" width=100% align="middle"/>

- Divide the data into private databases\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Shared Database to Services.png" alt="Shared Database to Services" width=100% align="middle"/>

- Deploy specialized databases \([_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Shared Database to Polyglot Persistence.png" alt="Shared Database to Polyglot Persistence" width=100% align="middle"/>

### Summary

A _Shared Repository_ encapsulates a system’s data, allowing for [data\-centric](../Part_1_Foundations/Arranging_communication.md#shared-data) development and kickstarting [_Service\-Based_](../Part_2_Basic_Metapatterns/Services.md#servicebased-architecture) architectures through simplifying interservice interactions\. Its downsides are a frozen data schema and limited performance\.

