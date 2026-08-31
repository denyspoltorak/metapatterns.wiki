When people discuss read\-write separation at the system level, they tend to imply [*CQRS*](https://martinfowler.com/bliki/CQRS.html) which dedicates a [pair of services](<Layered Services#command-query-responsibility-segregation-cqrs>), one each for handling read and write requests\. However, there are other ways to subdivide a system, and each of them can be used with read\-write separation:

## [Replicas](<Shards#persistent-copy-replica>)

We can deploy [*read\-only replicas*](<Polyglot Persistence#read-only-replicas>) of the system’s database for nearly unlimited scalability of read traffic without introducing distributed transactions or the need to resolve write conflicts\. This is because all the writes go to the same database replica\. However, the system still suffers from [*replication lag*](https://vibeengines.com/glossary/replication-lag) between the write and read replicas\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png" alt="An instance of a backend writes to a leader database which streams updates to database replicas. Other backend instances read from the replicas." loading="lazy" width=76%/>
</a>
</div>

## [Layers](<Layers>)

It is common to cache a subset of the system’s state in one of its upper layers so that the majority of read requests are answered without the need to access the rest of the system’s components\.

A [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) saves responses to the latest client *queries* \(read requests\) and reuses them to reply to matching incoming requests\. It cannot help with *commands* \(write request\) because a command will change something inside the system, and additionally even the cache itself must be updated after a command passes through it\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-Cache.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-Cache.png" alt="The cache layer remembers responses from the application and reuses them for incoling client queries." loading="lazy" width=100%/>
</a>
</div>

> The diagram shows *Invalidate\-On\-Write* caching\. There are other options with specific benefits and drawbacks\.

[*Control software*](<Four kinds of software#control-real-time-hardware-input>) usually involves an integrated *model* for the system it controls\. Its algorithms make decisions based on the embedded model without querying the real hardware\. And once a decision is made, it is then enacted in the hardware\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-Control.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-Control.png" alt="The control layer repeatedly queries the model layer and finally decides to send a request which is propagated down to the hardware components." loading="lazy" width=92%/>
</a>
</div>

## [Services](<Services>)

One or two of the system’s layers may serve commands and queries with functionally different components\.

[*Command Query Responsibility Segregation*](<Sandwich#command-query-responsibility-segregation-cqrs>) \(*CQRS*\) processes the commands and queries in separate modules or services\. That can be beneficial because one of the main concerns with commands is keeping the edited record’s data self\-consistent while queries often focus on aggregating multiple records\. These two activities have very little in common and even differ in the optimal representation of the data they process, therefore they are easy to separate\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS.png" alt="A large read and smaller write model between a user interface and database." loading="lazy" width=100%/>
</a>
</div>

[*Online Transaction Processing*](https://en.wikipedia.org/wiki/Online_transaction_processing) \(*OLTP*\) and [*Online Analytical Processing*](https://en.wikipedia.org/wiki/Online_analytical_processing) \(*OLAP*\), being the names for command\- and query\-optimized databases, respectively, bring read\-write separation to the [data layer](<Layers#data-persistence>)\. The [pair of OLTP and OLAP databases](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) used by a \(sub\)system may differ in their schema, engine, and even type \(SQL vs NoSQL\)\. Replication lag applies here as well\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-OLTP-OLAP.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-OLTP-OLAP.png" alt="Write requests go to the OLTP database. Read requests go to the OLAP database. The OLTP database streams changes to the OLAP database." loading="lazy" width=90%/>
</a>
</div>

CQRS and the OLAP/OLTP separation or read\-only database replicas [often go together](<Layered Services#command-query-responsibility-segregation-cqrs>):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-CQRS-Options.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-CQRS-Options.png" alt="The domain-level separation of CQRS can be combined with the data-level separation of read-only database replicas or a pair of OLTP and OLTP databases." loading="lazy" width=100%/>
</a>
</div>

## Time division

Surprisingly, some systems rely on read and write separation along the time axis\. In simple terms, it’s like using a system\-wide [readers\-writer lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock)\.

In [*\(Re\)Actor\-with\-Extractors*](<Monolith#inexact-reactor-with-extractors-phased-processing>), the entire system \(e\.g\. a computer game engine\) undergoes alternating read and write phases, allowing for efficient lock\-free simulation of multiple interacting objects\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20with%20Extractors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20with%20Extractors.png" alt="In the extraction phase components call each other and add actions to their queues. In the reaction phase they execute the actions from their queues but don't interact. The phases alternate." loading="lazy" width=100%/>
</a>
</div>

[*Multiversion Concurrency Control*](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) \(*MVCC*\) assigns each database request to a data [*snapshot*](https://en.wikipedia.org/wiki/Snapshot_isolation): queries operate on the current snapshot while a command requires a new snapshot to be allocated for future changes\. That resolves the [architectural forces conflict](<Forces, asynchronicity, and distribution#conflicting-forces>) between long\-running queries and real\-time updates at the cost of the queries returning stale data\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-MVCC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/RW-MVCC.png" alt="The database creates a snapshot of its data for every incoming write request. A read request is served from the latest snapshot. Unused snapshots are deleted." loading="lazy" width=100%/>
</a>
</div>

## Interleaving subsystems

A [*Data Mesh*](<Pipeline#data-mesh>) builds a graph of analytical data stores, called *Data Product Quanta* \(*DPQ*\), which exists in parallel to and is co\-located with the system it extracts data from\. That almost completely decouples the transactional and analytical data flows\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png" alt="A data mesh builds an extra graph of services that stream and process analytical data." loading="lazy" width=100%/>
</a>
</div>

## Summary

[*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) is far from being the only way to separate read and write requests at the system level\. Many other architectural patterns, from the ubiquitous [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) to much less well known [*\(Re\)Actor\-with\-Extractors*](<Monolith#inexact-reactor-with-extractors-phased-processing>) and [*Data Mesh*](<Pipeline#data-mesh>), apply the same principle in ingenious ways\.

| \<\< [Indirection in commands and queries](<Indirection in commands and queries>) | ^ [Comparison of architectural patterns](<Comparison of architectural patterns>) ^ | [Latency optimizations on the system level](<Latency optimizations on the system level>) \>\> |
| --- | --- | --- |