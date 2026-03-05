<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layered%20Services.png" alt="Layered Services" loading="lazy" width=100%/>
</a>
</div>

*Cut the cake\.* Divide each service into layers\.

<ins>Variants:</ins> 

- [Orchestrated](<Orchestration>) Three\-Layered Services,
- \(*Pipelined*\) [Choreographed](<Choreography>) Two\-Layered Services,
- \(*Pipelined*\) Command Query Responsibility Segregation \(CQRS\) \[[MP](<Books referenced#mp>), [LDDD](<Books referenced#lddd>)\]\.


<ins>Structure:</ins> Subdomain services divided into layers\.

<ins>Type:</ins> Implementation of [*Services*](<Services>), [*Pipeline*](<Pipeline>) or [*Monolith*](<Monolith>), respectively\.

*Layered Services* is an umbrella architecture for common implementations of systems of [*Services*](<Services>)\. It does not introduce any special features as layers are completely encapsulated by the service which they belong to\. Still, as the services may communicate at different layers, there are a couple of things to learn by exploring the subject matter\.

### Performance

*Layered Services* are similar to [*Services*](<Services>) performance\-wise: use cases that involve a single service are the fastest, those that need to synchronize states of multiple services are the slowest\.

Remarkable features of *Layered Services* include:

- Independent scaling of layers of the services\. It is common to have multiple [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \(with the number varying from service to service and changing dynamically under load\) of the layers that contain business logic while the corresponding data layers \(databases\) are limited to a single instance\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20sharding.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20sharding.png" alt="Layered Services - sharding" loading="lazy" width=100%/>
</a>
</div>

- The option to establish additional communication channels between lower layers in order to drive [*CQRS*](#command-query-responsibility-segregation-cqrs) databases \([read/write replicas](<Polyglot Persistence#read-only-replicas>) of the same database\) or [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) \(cached subsets of data from other services\) \[[MP](<Books referenced#mp>)\]\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20channels.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20channels.png" alt="Layered Services - channels" loading="lazy" width=100%/>
</a>
</div>

## Variants

*Layered Services* vary in the number of [layers](<Layers>) and in the layer through which the [services](<Services>) communicate:

## Orchestrated Three\-Layered Services 

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Three-Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Three-Layered%20Services.png" alt="Three-Layered Services" loading="lazy" width=100%/>
</a>
</div>

Probably the most common backend architecture has [three layers](<Layers#domain-driven-design-ddd-layers>): [*application*](<Layers#application-use-cases-or-integration>), [*domain*](<Layers#domain-business-rules-or-model>), and *infrastructure* \[[DDD](<Books referenced#ddd>)\]\. The application layer [*orchestrates*](<Orchestration>) the domain layer\.

If such an architecture is divided into [services](<Services>), each of them receives a part of every layer, including application, which means that now there are as many *Orchestrators* as services\. Each *Orchestrator* implements the API of its service by integrating \(calling or messaging into\) the domain layer of its service and APIs of other services, which makes all the *Orchestrators* interdependent:

### Dependencies

The upper \([*application*](<Layers#application-use-cases-or-integration>)\) layer of each service orchestrates both its middle \(*domain*\) layer and the upper layers of other services, resulting in [mutual orchestration and interdependencies](<Orchestration#mutual-orchestration>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png" alt="Mutual Orchestration - 4" loading="lazy" width=100%/>
</a>
</div>

The good thing is that the majority of the code belongs to the domain layer which depends only on its databases\. The bad thing is that changes in the application of one service may affect the application layers of all of the other services\.

### Relations

*Three\-layered services*:

- Implement [*Services*](<Services>)\.
- Are derived from [*Layers*](<Layers>) and [*Services*](<Services>)\.
- Have multiple [*Integration \(sub\)Services*](<Orchestrator#integration-micro-service-application-service>) \([*Orchestrators*](<Orchestrator>)\)\.


### Evolutions

*Orchestrated Layered Services* may become coupled, which is resolved either by merging their layers:

- A part of or the whole [*application layer*](<Layers#application-use-cases-or-integration>) can be merged into a shared [*Orchestrator*](<Orchestrator>)\.
- Some or all the [*databases*](<Layers#data-persistence>) can be united into a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) or shared as [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Both the *application* and *data* layers can be merged into a [*Sandwich*](<Sandwich>)*\.*


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%201.png" alt="Three-Layered Services - 1" loading="lazy" width=100%/>
</a>
</div>

or by building derived datasets:

- A [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) \[[MP](<Books referenced#mp>)\] inside a service aggregates any events from other services which its owner is interested in\.
- A dedicated [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \[[MP](<Books referenced#mp>)\] captures the whole system’s state by subscribing to events from all the services\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%202.png" alt="Three-Layered Services - 2" loading="lazy" width=100%/>
</a>
</div>

If the services become too large:

- The middle layer can be split into [*Sandwiches*](<Sandwich>) or [*Cells*](<Hexagonal Architecture#examples--cell>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%203.png" alt="Three-Layered Services - 3" loading="lazy" width=100%/>
</a>
</div>

## Choreographed Two\-Layered Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Two-Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Two-Layered%20Services.png" alt="Two-Layered Services" loading="lazy" width=100%/>
</a>
</div>

If there is no [*orchestration*](<Orchestration>), there is no role for the [*application* layer](<Layers#application-use-cases-or-integration>)\. [*Choreographed*](<Choreography>) systems are made up of services that implement individual steps of request processing\. The sequence of actions \(*integration logic*\) which three\-layered systems put in the [*Orchestrators*](<Orchestrator>) now moves to the graph of *event channels* between the services\. This means that with choreography the high\-level part of the business logic \(use cases\) exists outside of the code of the constituent services\.

### Dependencies

Dependencies are identical to those of a [*Pipeline*](<Pipeline>) or [*choreographed*](<Choreography>) [*Services*](<Services>) except that each service also depends on its database\.

### Relations

*Two\-layered services*:

- Implement [*Pipeline*](<Pipeline>)\.
- Are derived from [*Layers*](<Layers>) and [*Pipeline*](<Pipeline>)\.


### Evolutions

If *Choreographed Layered Services* become coupled:

- The *business logic* of two or more services can be merged together, resulting in [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Some databases can be united into a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) or shared as [*Polyglot Persistence*](<Polyglot Persistence>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%201.png" alt="Two-Layered Services - 1" loading="lazy" width=100%/>
</a>
</div>

[*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) \[[MP](<Books referenced#mp>)\] or [*Query Services*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \[[MP](<Books referenced#mp>)\] are also an option:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%202.png" alt="Two-Layered Services - 2" loading="lazy" width=100%/>
</a>
</div>

An overgrown service can be:

- Split in two


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%203.png" alt="Two-Layered Services - 3" loading="lazy" width=100%/>
</a>
</div>

## [Command Query Responsibility Segregation](<Sandwich#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS.png" alt="CQRS" loading="lazy" width=100%/>
</a>
</div>

*Command Query Responsibility Segregation* \(*CQRS*\) \[[MP](<Books referenced#mp>), [LDDD](<Books referenced#lddd>)\] is, essentially, the division of a [layered](<Layers>) application or a service into two \(rarely more\) [services](<Services>), one of which is responsible for write access \(handling *commands*\) to the domain data while the other\(s\) deal with read access \(*queries*\), thus [creating](<Pipelines in architectural patterns>) a data [*pipeline*](<Pipeline>) \(see the diagram below\)\. Such an architecture makes sense when the write and read operations don’t rely on a common vision \(*model*\) of the domain, for example, writes are individual changes \([*OLTP*](https://en.wikipedia.org/wiki/Online_transaction_processing)\) that require cross\-checks and validation of input while reads show aggregated data \([*OLAP*](https://en.wikipedia.org/wiki/Online_analytical_processing)\) and may take long time to complete \(meaning that [*forces*](<Forces, asynchronicity, and distribution>) for the read and write paths differ\)\. If there is nothing to share in the code, why not separate the implementations?

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20pipeline%20view.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20pipeline%20view.png" alt="CQRS - pipeline view" loading="lazy" width=100%/>
</a>
</div>

This separation brings in the pros and cons of [*Services*](<Services>): commands and queries may differ in technologies \(including database schemas or even types\), forces, and teams at the expense of [consistency](https://en.wikipedia.org/wiki/Eventual_consistency) \(database replication delay\) and increasing the system’s complexity\. In addition, for read\-heavy applications the read database\(s\) is easy to scale\.

*CQRS* has several variations:

- The database may be shared, commands and queries may use dedicated databases, or the read service may maintain a [*Memory Image*](https://martinfowler.com/bliki/MemoryImage.html) / [*Materialized View*](<Polyglot Persistence#memory-image-materialized-view>) \[[DDIA](<Books referenced#ddia>)\] fed by events from the write service \(as in other kinds of *Layered Services*\)\.
- Data [replication](<Shards#persistent-copy-replica>) may be implemented as a [*pipeline*](<Pipeline>) between the databases \(based on nightly snapshots or [log\-based replication](https://www.dremio.com/wiki/log-based-replication/)\) or a [direct event feed](https://martinfowler.com/bliki/EagerReadDerivation.html) from the OLTP code to the OLAP database\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20subtypes.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20subtypes.png" alt="CQRS - subtypes" loading="lazy" width=100%/>
</a>
</div>

It is noteworthy that while ordinary *Layered Services* usually communicate through their upper\-level components that drive use cases, a *CQRS* system is held together by spreading data changes through its lowest layer\.

Examples: Martin Fowler has a [short article](https://martinfowler.com/bliki/CQRS.html) and Microsoft a [longer one](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)\.

### Dependencies

Each backend depends on its database \(its technology and schema\)\. The OLTP to OLAP data replication requires an additional dependency that corresponds to the way the replication is implemented:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/CQRS.png" alt="CQRS" loading="lazy" width=100%/>
</a>
</div>

### Relations

*CQRS*:

- Implements [*Monolith*](<Monolith>) \(a whole *system* or a single [*service*](<Services>)\)\.
- Is derived from [*Layers*](<Layers>) and [*Pipeline*](<Pipeline>)\.
- Is a development of [*Polyglot Persistence*](<Polyglot Persistence>)\.


### Evolutions

- You will usually need a [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) or an [*API Gateway*](<Proxy#api-gateway>) to segregate commands from queries\.
- If the commands and queries become intermixed, the business logic can be merged together but the databases are left separate, resulting in [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Both read and write backends can be split into [*Layers*](<Layers>) or [*Services*](<Services>) \(yielding [*Cells*](<Hexagonal Architecture#examples--cell>)\)\.
- Applying [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) may further improve performance\.
- Multiple schemas or even kinds of OLAP databases can be used simultaneously \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/CQRS.png" alt="CQRS" loading="lazy" width=100%/>
</a>
</div>

## Summary

*Layered Services* is an umbrella pattern that conjoins:

- *Three\-Layered Services* where each service [*orchestrates*](<Orchestration>) other services\.
- *Two\-Layered Services* that form a [*Pipeline*](<Pipeline>)\.
- *CQRS* that separates read and write request processing paths\.


| \<\< [Fragmented metapatterns](<Fragmented metapatterns>) | ^ [Fragmented metapatterns](<Fragmented metapatterns>) ^ | [Polyglot Persistence](<Polyglot Persistence>) \>\> |
| --- | --- | --- |