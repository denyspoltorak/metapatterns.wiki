## Polyglot Persistence

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Polyglot Persistence.png" alt="Polyglot Persistence" width=100% align="middle"/>

_Unbind your data\._ Use multiple specialized databases\.

<ins>Known as:</ins> Polyglot Persistence\.

<ins>Aspects:</ins> those of the [databases](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) involved\.

<ins>Variants:</ins> 

Independent storage:

- Specialized Databases,
- Private and Shared Databases,
- Data File / Content Delivery Network \(CDN\)\.


Derived storage:

- Read\-Only Replica,
- [Reporting Database](https://martinfowler.com/bliki/ReportingDatabase.html) / CQRS View Database \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] / Event\-Sourced View \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] / Source\-Aligned \(Native\) Data Product Quantum \(DPQ\) of Data Mesh \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\],
- [Memory Image](https://martinfowler.com/bliki/MemoryImage.html) / Materialized View \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\],
- Query Service \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] / Front Controller \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](../Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] / Data Warehouse \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] / Data Lake \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] / Aggregate Data Product Quantum \(DPQ\) of Data Mesh \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\],
- External Search Index,
- Historical Data / [Data Archiving](https://www.datacore.com/glossary/what-is-data-archiving/),
- Database Cache / [Cache\-Aside](https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy)\.


<ins>Structure:</ins> A layer of data services used by higher\-level components\.

<ins>Type:</ins> Extension, derived from [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Performance is fine\-tuned for various data types and use cases | The peculiarities of each database need to be learned |
| Less load on each database | Muсh more work for the DevOps team |
| The databases may satisfy conflicting forces | More points of failure in the system |
|  | Consistency is hard or slow to achieve |


<ins>References:</ins> The [original](https://martinfowler.com/bliki/PolyglotPersistence.html) and closely related [CQRS](https://martinfowler.com/bliki/CQRS.html) articles from Martin Fowler, chapter 7 of \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], chapter 11 of \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] and much information dispersed all over the Web\.

You can choose a dedicated technology for each kind of data or pattern of data access in your system\. That improves performance \(as each database engine is optimized for a few use cases\), distributes load between the databases, and may solve conflicts between forces \(like when you need both low latency and large storage\)\. However, you’ll likely have to hire several experts to get the best use of and to support the multiple databases\. Moreover, having your data spread over multiple databases makes it the application’s responsibility to keep the data in sync \(by implementing some kind of distributed transactions or making sure that the clients don’t get stale data\)\.

<details>
<summary>#### Performance</summary>

_Polyglot Persistence_ aims at improving performance through the following means:

- Optimize for [specific data use cases](#specialized-databases)\. It is impossible for a single database to be good at everything\.
- Redirect read traffic to [read\-only database _replicas_](#readonly-replica)\. The write\-enabled _leader_ database then processes only the write requests\.
- [_Cache_ any frequently used data](#database-cache-cacheaside) in a fast in\-memory database to let the majority of client requests be served without hitting the slower persistent storage\.
- Build a [_view_ of the states of other services](#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) in the system to avoid querying them\.
- Maintain an external [_index_](#external-search-index) or [_Memory Image_](#memory-image-materialized-view) for use with tasks that don’t need the history of changes\.
- [Purge old data](#historical-data-data-archiving) to a slower storage\.
- Store read\-only sequential [data as files](#data-file-content-delivery-network-cdn), often close to the end users who download them\.


Read\-write separation introduces a [replication lag](https://medium.com/@Ian_carson/replication-lag-82c736081e32) which is a pain when data consistency is important for the system’s clients\.

</details>
<details>
<summary>#### Dependencies</summary>

In general, each service depends on all of the databases which it uses\. There may also be an additional dependency between the databases if they share a dataset \(one or more databases are derived\)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png" alt="PolyglotPersistence" width=100% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Polyglot Persistence_ <ins>helps</ins>:

- _High load and low latency projects\. [Specialized Databases_](#specialized-databases) shine when given fitting tasks\. [_Caching_](#database-cache-cacheaside) and [_Read\-Only Replicas_](#readonly-replica) take the load off the main database\. [_External Search Indices_](#external-search-index) save the day\.
- _Event sourcing\. [Materialized Views_](#memory-image-materialized-view) maintain the current states of the system’s components\.
- _Conflicting forces_\. An instance of a stateless service inherits many of the qualities of the database which it accesses for any given request it is processing\. When there are several databases, the qualities of a service instance may vary from request to request,depending on which database is involved\.


_Polyglot Persistence_ may <ins>harm</ins>:

- _Small projects\._ Properly setting up and maintaining multiple databases is not that easy\.
- _High availability_\. Each database which your system uses will tend to fail in its own crazy way\.
- _User experience_\. For systems with read\-write database separation the replication lag between the databases will make you [choose](https://medium.com/@Ian_carson/replication-lag-82c736081e32) between reading changes from the _leader_ \(write database\), adding synchronization code to your application to wait for the read database to be updated, and risking returning outdated results to the users\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Polyglot Persistence.png" alt="Polyglot Persistence" width=100% align="middle"/>

_Polyglot Persistence_:

- Extends [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers), or [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.
- Is derived from [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) \(persistence layer\) or [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.
- Variants with derived databases have an aspect of [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) and are closely related to [_CQRS_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs)\.


</details>
### Variants with independent storage

Many cases of _Polyglot Persistence_ use multiple datastores just because there is no single technology that matches all the application’s needs\. The databases used are filled with different subsets of the system’s data:

<details>
<summary>#### Specialized Databases</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/PP - Specialized.png" alt="PP - Specialized" width=100% align="middle"/>

Databases [vary in their optimal use cases](https://www.jamesserra.com/archive/2015/07/what-is-polyglot-persistence/)\. You can employ several different databases to achieve the best performance for each kind of data that you persist\.

</details>
<details>
<summary>#### Private and Shared Databases</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/PP - Private and Shared.png" alt="PP - Private and Shared" width=100% align="middle"/>

If several services or shards become coupled through a subset of the system’s data, that subset can be put into a separate database which is accessible to all the participants\. All the other data remains private to the [shards](../Part_2_Basic_Metapatterns/Shards.md#shards) or [services](../Part_2_Basic_Metapatterns/Services.md#services)\.

</details>
<details>
<summary>#### Data File, Content Delivery Network \(CDN\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/PP - File Storage.png" alt="PP - File Storage" width=100% align="middle"/>

Some data is happy to stay in files\. Web frameworks load web page templates from OS files and store images and videos in a _Content Delivery Network_ \(_CDN_\) which replicates the data all over the world so that each user downloads the content from the nearest server \(which is faster and cheaper\)\.

</details>
### Variants with derived storage

In other cases there is a single writable database \(_system of record_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\) which is the main _source of truth_ from which the other databases are derived\. The primary reason to use several databases is to [relieve the main database of read requests](#readonly-replica) and maybe support some additional qualities: special kinds of queries, aggregation for [_materialized_](#memory-image-materialized-view) and [_CQRS views_](#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh), full text search for [_text indices_](#external-search-index), huge dataset size for [_historical data_](#historical-data-data-archiving) or low latency for an [_in\-memory cache_](#database-cache-cacheaside)\.

The updates to the derived databases may come from:

- the main database as [_Change Data Capture_](https://www.dremio.com/wiki/change-data-capture/) \(_CDC_\) \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] \(a log of changes\),
- the application after it changes the main database \(see caching strategies below\),
- another service as _event stream_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\],
- a dedicated _indexer_ that periodically crawls the main database or web site\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/PP - Derived Storage.png" alt="PP - Derived Storage" width=100% align="middle"/>

<details>
<summary>#### Read\-Only Replica</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Read-only Replica.png" alt="Read-only Replica" width=71% align="middle"/>

Multiple instances of the database are deployed and one of them is the _leader_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] instance which processes all writes to the system’s data\. The changes are then replicated to the other instances \(via [_Change Data Capture_](https://www.dremio.com/wiki/change-data-capture/) \(_CDC_\)\) which are used for read requests\. Distributing workload over multiple instances increases maximum read throughput which the system is capable of, as the database is usually the system’s bottleneck\. Having several running [_replicas_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) greatly improves reliability and allows for nearly instant recovery of database failures as any replica may quickly be promoted to the leader role to serve write traffic\.

</details>
<details>
<summary>#### Reporting Database, CQRS View Database, Event\-Sourced View, Source\-Aligned \(Native\) Data Product Quantum \(DPQ\) of Data Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Reporting DB and CQRS View.png" alt="Reporting DB and CQRS View" width=100% align="middle"/>

It is common wisdom that a database is good for either _OLTP_ \(transactions\) or _OLAP_ \(queries\)\. Here we have two databases: one optimized for commands \(write traffic protected with transactions\) and another one for complex analytical queries\. The databases differ at least in schema \(OLAP schema is optimized for queries\) and often vary in type \(e\.g\. SQL vs NoSQL\)\.

A [_Reporting Database_](https://martinfowler.com/bliki/ReportingDatabase.html) \(or _Source\-Aligned \(Native\) Data Product Quantum_ of [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]\) derives its data from a write\-enabled database in the same subsystem \(service\) while a _CQRS View_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] or _Event\-Sourced View_ \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] is fed a stream of events from another service from which it filters the data relevant to its owner\. This way a _CQRS View_ lets its owner service query \(its replica of\) the data that originally belonged to other services\.

</details>
<details>
<summary>#### Memory Image, Materialized View</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Memory Image.png" alt="Memory Image" width=100% align="middle"/>

_Event sourcing_ \(of [_Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) or [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices)\) is all about changes\. A service persists only _changes_ to its data instead of the _current_ data\. As a result, the service needs to aggregate its history into a [_Memory Image_](https://martinfowler.com/bliki/MemoryImage.html) \(_Materialized View_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\) by loading a snapshot and replaying any further events to rebuild its current state \(which other architectural styles store in databases\) and start operating\.

</details>
<details>
<summary>#### Query Service, Front Controller, Data Warehouse, Data Lake, Aggregate Data Product Quantum \(DPQ\) of Data Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Query Service.png" alt="Query Service" width=100% align="middle"/>

A _Query Service_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] \(or _Aggregate Data Product Quantum_ of [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]\) subscribes to events from several full\-featured services and aggregates them into its database, making it a [_CQRS View_](#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) of several services or even the whole system\. If any other service or a data analyst needs to process data which belongs to multiple services, it retrieves it from the _Query Service_ which has already joined the data streams and represents the join in a convenient way\.

A [_Front Controller_](../Part_3_Extension_Metapatterns/Combined_Component.md#front-controller) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](../Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] is a _Query Service_ embedded in the first \(user\-facing\) service of a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\. It collects status updates from downstream components of the _Pipeline_ to track the state of every request being processed by the _Pipeline_\.

_Data Warehouse_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] and _Data Lake_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] are _analytical_ databases that connect directly to and import all the data from the _operational_ \(main\) databases of all the system’s services\. A _Data Warehouse_ translates the imported data into its own unified schema while a _Data Lake_ stores the imported data in its original formats\.

</details>
<details>
<summary>#### External Search Index</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Search Index.png" alt="Search Index" width=100% align="middle"/>

Some domains require a kind of search which is not naturally supported by ordinary database engines\. Full text search, especially [NLP](https://en.wikipedia.org/wiki/Natural_language_processing)\-enabled, is one such case\. Geospatial data may be another\. If you are comfortable with your main database\(s\), you can set up an _External Search Index_ by deploying a product dedicated to the special kind of search that you need and feeding it updates from your main database\.

</details>
<details>
<summary>#### Historical Data, Data Archiving</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Historical Data.png" alt="Historical Data" width=92% align="middle"/>

It is common to store the history of sales in a database\. However, once a month or two has passed, it is very unlikely that the historical records will ever be edited\. And though they are queried on very rare occasions, like audits, they still slow down your database\. Some businesses offload any data older than a couple of months to a cheaper [_archive storage_](https://www.datacore.com/glossary/what-is-data-archiving/) which does not allow changes to the data and has limited query capabilities in order to keep the main datasets small and fast\.

</details>
<details>
<summary>#### Database Cache, Cache\-Aside</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png" alt="Cache-Aside" width=80% align="middle"/>

Database queries are resource\-heavy while databases scale only to a limited extent\. That means that a highly loaded system benefits from bypassing its main database with as many queries as possible, that is usually achieved by storing recent queries and their results in an in\-memory database \([_Cache\-Aside_](https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy)\)\. Each incoming query is first looked for in the fast cache, and if it is found then you are lucky to get the result immediately without having to consult the main database\.

Keeping the cache consistent with the main database is the hard part\. There are quite a few strategies \(some of them treat the [cache as a _Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache) for the database\): [write\-through](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy), [write\-behind](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern), [write\-around](https://www.enjoyalgorithms.com/blog/write-around-caching-pattern) and [refresh\-ahead](https://www.enjoyalgorithms.com/blog/refresh-ahead-caching-pattern)\.

</details>
### Evolutions

_Polyglot Persistence_ with derived storage can often be made subject to _CQRS_:

- The service that uses the read and write databases is [split into separate read and write services](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor Persistence - 1.png" alt="Polyglor Persistence - 1" width=100% align="middle"/>

### Summary

_Polyglot Persistence_ employs several specialized databases to improve performance, often at the cost of eventual data consistency or implementing transactions in the application\.

