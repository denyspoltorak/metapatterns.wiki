## Services

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Services.png" alt="Services" width=100% align="middle"/>

*Divide and conquer\.* Gain flexibility through decoupling subdomains\.

<ins>Known as:</ins> Services, Domain Services \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip) and [SAHP](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5), but [not](Part_6_Analytics/Ambiguous_patterns.md#domain-services) [DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.

<ins>Variants:</ins> [*Pipeline*](Part_2_Basic_Metapatterns/Pipeline.md#pipeline) has a dedicated chapter\. Many modifications are listed in the [Evolutions section](#evolutions)\.

By isolation:

- Synchronous modules: [Modular Monolith](https://medium.com/design-microservices-architecture-with-patterns/microservices-killer-modular-monolithic-architecture-ac83814f6862) \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] \(Modulith\),
- Asynchronous modules: [Modular Monolith](https://medium.com/design-microservices-architecture-with-patterns/microservices-killer-modular-monolithic-architecture-ac83814f6862) \(Modulith\) / [Embedded Actors](https://medium.com/itnext/introduction-to-software-architecture-with-actors-part-1-89de6000e0d3),
- Multiple processes,
- Distributed runtime: [Function as a Service](https://www.bmc.com/blogs/serverless-faas/) \(FaaS\) \(including [Nanoservices](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22)\) / [Backend Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- Distributed services: Service\-Based Architecture \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Space\-Based Architecture \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Microservices\.


By communication:

- Direct method calls,
- [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)s and commands \(request/confirm pairs\),
- Notifications \(pub/sub\) and shared data,
- \(inexact\) No communication\.


By size:

- Whole subdomain: Domain Services \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Part of a subdomain: Microservices,
- Class\-like: [Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- Single function: [FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [Nanoservices](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22)\.


By internal structure:

- Monolithic service,
- Layered service,
- Hexagonal service,
- Scaled service,
- Cell \([WSO2 definition](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md)\) \(service of services\) / Domain \([Uber definition](https://www.uber.com/blog/microservice-architecture/)\) / Cluster \[[DEDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\.


Examples:

- Service\-Based Architecture \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip) but [not](Part_6_Analytics/Ambiguous_patterns.md#servicebased-architecture) [DEDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\],
- Microservices \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- [Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- \(inexact\) Nanoservices \(API layer\),
- \(inexact\) Device Drivers\.


<ins>Structure:</ins> A component per subdomain\.

<ins>Type:</ins> Main\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Supports large codebases | Global use cases are hard to debug |
| Multiple development teams and technologies | Poor latency in global use cases |
| Forces may vary by subdomain | No good way to share state between services |
|  | The domain structure should never change |
|  | Operational complexity |


<ins>References:</ins> \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] has a chapter on *Service\-Based Architecture*; \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is dedicated to *Microservices*\.

Splitting a [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) by *subdomain* allows for mostly independent properties, development, and deployment of the resulting components\. However, for the system to benefit from the division, the subdomains must be loosely coupled and, ideally, of comparable size\. In that case the partitioning can reduce complexity of the project’s code by cutting accidental dependencies between the subdomains\. Moreover, if one of the resulting services grows unmanageably large, it can often be further partitioned by sub\-subdomains to form a [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\. This flexibility is paid for through the complexity and performance of use cases which involve multiple subdomains\. Another issue to remember is that boundaries between services are [nearly impossible](https://martinfowler.com/bliki/MonolithFirst.html) to move at later project stages as the services grow to vary in technologies and implementation styles, thus separation into services assumes perfect practical knowledge of the domain and relatively stable requirements\.

> [Research](https://www.qsm.com/team-size-can-be-key-successful-software-project) shows that when more than five programmers work on the same subject, their performance degrades\. Therefore, if we want our employees to be efficient, they should be grouped into small teams and each team should be given ownership of a dedicated component\.

<details>
<summary>

#### Performance
</summary>

Interservice communication is relatively slow and resource\-consuming, therefore it should be kept to a minimum\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Services.png" alt="Services" width=100% align="middle"/>

The perfect case is when a single service has enough authority to answer a client’s request or process an event\. That case should not be that rare as a service covers a whole subdomain while subdomains are expected to be loosely coupled \(by definition\)\.

Worse is when an event starts a chain reaction throughout the system, likely looping back a response to the original service or changing the target state of another controlled subsystem\.

In the slowest scenario a service needs to synchronize its state with multiple other services, usually via *locks* and *distributed transactions*\.

Multiple [instances](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of an individual service may be deployed to improve throughput of the system\. However, such a case will likely need a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) or [*Load Balancer*](Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) to distribute interservice requests among the instances and a [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) to store and synchronize any non\-shardable \(accessed by several instances\) state\.

</details>
<details>
<summary>

#### Dependencies
</summary>

When we see a service to *request* help from other services and then receive the results \(in a *confirmation* message\), that service [*orchestrates*](Part_1_Foundations/Arranging_communication.md#orchestration) the services it uses\. Services often orchestrate each other because the subdomain a service is dedicated to is not independent of other subdomains\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-1.png" alt="Services-1" width=100% align="middle"/>

Another way for services to communicate is [*choreography*](Part_1_Foundations/Arranging_communication.md#choreography) – when a service sends a *command* or publishes a *notification* and does not expect any response\. This is characteristic of [*Pipelines*](Part_2_Basic_Metapatterns/Pipeline.md#pipeline) which are covered in the next chapter\. Right now we should note that orchestration and choreography may be intermixed, in which case a service depends on all the services it uses or subscribes to\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-2.png" alt="Services-2" width=100% align="middle"/>

If the system relies on notifications \(services publish *domain events*\), it is possible to avoid interservice *queries* \(pairs of a *read* request and confirmation with the data retrieved\) by aggregating data from notifications in a [*CQRS* \(or *materialized*\) *View*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], which can reside [in memory](https://martinfowler.com/bliki/MemoryImage.html) or in a database\. Views can be planted inside every service that needs data owned by other services or can be gathered into a dedicated [*Query Service*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. Though the main goal of *CQRS Views* is to resolve distributed joins from databases of multiple services, they also help [remove dependencies](Part_6_Analytics/Comparison_of_architectural_patterns.md#query-olap-systems) in the code of services and optimize out interservice queries, simplifying APIs and improving performance\. Further examples will be discussed in the chapter on [*Polyglot Persistence*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-3.png" alt="Services-3" width=100% align="middle"/>

In general, a large service should wrap its dependencies with an [*Anticorruption Layer*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], following the ideas of [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\. The layer consists of *Adapters* \[[GoF](Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] between the internal domain model of the service and the APIs of the components it uses\. The *Adapters* isolate the business logic from the external environment, granting that no change in the interface of an external service or library may ever take much work to support on the side of the team that writes our business logic as all the ensuing updates are limited to a small adapter\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-4.png" alt="Services-4" width=100% align="middle"/>

</details>
<details>
<summary>

#### Applicability
</summary>

*Services* are <ins>good</ins> for:

- *Large projects\.* With multiple services developed independently, a project may grow well above 1 000 000 lines of code and still be comfortable to work on as every team needs to know only the medium\-sized component it owns\.
- *Specialized teams\.* Each service would often be written and supported by a dedicated team that invests its time in learning its subdomain\. This way no one needs to have a detailed knowledge of the full set of requirements, which is next to impossible in large domains\.
- *Varied forces*\. In system and embedded programming, components of wildly varying behaviors need to be managed\. Each of them is controlled by a dedicated service \(called *driver*\) which adapts to the specifics of the managed subsystem\.
- *Flexible scaling\.* Some services may be under more load than others\. It makes sense to deploy multiple instances of heavily loaded services\.


*Services* <ins>should be avoided</ins> in:

- *Cohesive domains\.* If everything strongly depends on everything, any attempt to cut the knot with interfaces is going to [make things worse](Part_1_Foundations/Modules_and_complexity.md#coupling-and-cohesion) unless the project is already dying because of its huge codebase, in which case you have nothing to lose\.
- *Unfamiliar domains*\. If you don’t understand the intricacies of the system you are going to build, you may [misalign the interfaces](https://martinfowler.com/bliki/MonolithFirst.html) and, by the time that the mistakes come to light, the architecture will be too hard to change \[[LDDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\. The coupled *Services* you get may actually be worse than a [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith)\.
- *Quick start*\. It takes effort to design good interfaces and contracts for *Services* and managing multiple deployment units is not free of trouble\. Debugging will be an issue\.
- *Low latency*\. If the system as a whole needs to react to events in real time, complex services should be avoided\. Nevertheless, an individual service can provide low latency for local use cases \(when a single service has enough authority to react to the incoming event\), wherefore [simple non\-blocking actors](#asynchronous-modules-modular-monolith-modulith-embedded-actors) are widely used in [control software](Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.


</details>
<details>
<summary>

#### Relations
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Services.png" alt="Services" width=100% align="middle"/>

- Division by subdomain can be applied to [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) to form [*Service\-Oriented Architecture*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) \(layers of services\); to [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy), [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), or [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) to make [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff); to a [\(shared\) database](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) resulting in [*Polyglot Persistence*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.
- Services can be extended with a [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy), [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware), or [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.
- Each service can be implemented by [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) \(making a [*layered service*](Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)\), [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture), or a [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.


</details>
### Variants by isolation

Division by subdomain is so commonplace and varied that no universal terminology emerged over the years\. Below is my summary, in no way complete, of several ways such systems vary\. Each section lists the well\-known architectures it applies to\.

First and foremost, there are multiple grades between a cohesive [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) and distributed *Services*\. You should choose incrementally when to stop because the benefits of these next stages \(color\-coded below\) may not outweigh their drawbacks for your project\.

> I review here only the most common options while a few more esoteric architectures are found in [Volodymyr Pavlyshyn’s overview](https://volodymyrpavlyshyn.medium.com/monoliths-microlith-moduliths-self-contained-systems-a-system-of-systems-nano-services-cf3e9e1869c0)\. 

<details>
<summary>

#### Synchronous modules: Modular Monolith \(Modulith\)
</summary>

The first stage to take when designing a large project is the division of the codebase into loosely coupled modules that match subdomains \(*bounded contexts* \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\)\. If successful, that parallelizes development to a team per module while the entire application still runs in a single process, thus it stays easy to debug, the modules can share data, and any crash kills the whole system \(you don’t need to take care of partial failures\)\. You pay by establishing boundaries which will not be easy to move in the future\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| <span style="color:green">Multi\-team development</span> | <span style="color:red">Subdomain boundaries are settled</span> |


</details>
<details>
<summary>

#### Asynchronous modules: Modular Monolith \(Modulith\), Embedded Actors
</summary>

The next stage is separating the modules’ execution threads and data\. Each module becomes a kind of [*actor*](https://en.wikipedia.org/wiki/Actor_model) that communicates with other components through messaging\. Now your modules don’t block each other’s execution and you can [replay events](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) at the cost of nightmarish debugging and no clean way to share data between or synchronize the state of the components\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are settled |
| <span style="color:green">Event replay</span> | <span style="color:red">No good way to share data or synchronize state</span> |
| <span style="color:green">Some independence of module qualities</span> | <span style="color:red">Hard to debug</span> |


</details>
<details>
<summary>

#### Multiple processes
</summary>

There is also the option of running system components as separate binaries which lets them vary in technologies, allows for granular updates, and addresses stability \(a web browser does not stop when one of its tabs crashes\)\. But it adds a whole dimension of error recovery and partially executed scenarios\. Moreover, divergency of technologies makes moving pieces of code between the services impossible\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are <span style="color:red">frozen</span> |
| Event replay | No good way to share data or synchronize state |
| Independence of component qualities <span style="color:green">and technologies</span> | Hard to debug |
| <span style="color:green">Single\-component updates</span> | <span style="color:red">Needs error recovery routines</span> |
| <span style="color:green">Software fault isolation</span> | <span style="color:red">Data inconsistencies after partial crashes</span> |
| <span style="color:green">Limited granular scalability</span> |  |


</details>
<details>
<summary>

#### Distributed runtime: Function as a Service \(FaaS\) \(including Nanoservices\), Backend Actors
</summary>

Modern distributed [runtimes](https://en.wikipedia.org/wiki/Runtime_system) create a virtual namespace that may be deployed on a single machine or over a network\. They may redistribute running components over servers in a way to minimize network communication and may offer distributed debugging\. With [*Actors*](https://en.wikipedia.org/wiki/Actor_model), if one of them crashes, that generates a message to another actor which may decide on how to handle the error\. The convenience of using a runtime has the dark side of vendor lock\-in\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No good way to share data or synchronize state |
| Independence of component qualities ~and technologies~ | Hard to debug |
| Single\-component updates | Needs error recovery routines |
| <span style="color:green">Full</span> fault isolation | ~Data inconsistencies after partial crashes~ |
| <span style="color:green">Full dynamic</span> granular scalability | <span style="color:red">Vendor lock\-in</span> |
|  | <span style="color:red">Moderate communication overhead</span> |
|  | <span style="color:red">Moderate performance overhead caused by the framework</span> |


</details>
<details>
<summary>

#### Distributed services: Service\-Based Architecture, Space\-Based Architecture, Microservices
</summary>

Fully autonomous services run on dedicated servers or virtual machines\. This way you employ resources of multiple servers, but the communication between them is both unstable \(requests may be lost, reordered or duplicated\) and slow and debugging tends to be very hard\. [*Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based \([*Microservices*](Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) and [*Space\-Based*](Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture)\) architectures provide dynamic scaling under load\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No ~<span style="color:red">good</span>~ way to share data or synchronize state |
| Independence of component qualities and technologies | <span style="color:red">Very</span> hard to debug |
| Single\-component updates | Needs error recovery routines |
| <span style="color:green">Full</span> fault isolation | Data inconsistencies after partial crashes |
| <span style="color:green">Full \(dynamic for *Mesh*\)</span> granular scalability | <span style="color:red">High communication overhead</span> |


</details>
### Variants by communication

Services also differ in the way they communicate which influences some of their properties:

<details>
<summary>

#### Direct method calls
</summary>

When components run inside the same process and share execution threads, one component can call another\. That is blazingly fast and efficient, but you should take care to protect the module’s state from simultaneous access by multiple threads \(and yes, [*deadlocks*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) do happen in practice\)\. Moreover, it is hard to know what the module you call is going to call in its turn, while you are waiting on it – thus no matter how much you optimize your code, its performance depends on that of other components, often in subtle ways\.

</details>
<details>
<summary>

#### RPCs and commands \(request/confirm pairs\)
</summary>

If a service [calls into another service](https://en.wikipedia.org/wiki/Remote_procedure_call) or requests it to act and return results \(this is how method calls are implemented in distributed systems\) it has to store the state of the scenario it is executing for the duration of the call \(until the confirmation message is received\)\. That uses resources: the stored state is kept in RAM and the interruption and resumption of the execution wastes CPU cycles on context switch and on the resulting cache misses\. Blocked threads are especially heavy while coroutines or fibers are more lightweight but are still not free\.

Another trouble with distributed systems comes from error recovery: if your component did not receive a timely response, you don’t know if your request was \(or is being, or will be\) executed by its target – and you need to be really careful about possible data corruption if you retry it and it is executed twice \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\.

> If a request is duplicated \(as a slow network, overloaded service, or lost confirmation may cause a retry\), it is important to make sure that the second \(or parallel\) execution of the request does not change the system’s data\. This is achieved either by using [*idempotent*](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples) logic \(which is based on assignment instead of increasing or decreasing values in place\), or by writing the id of the last processed message to the database \(and checking that the incoming message’s id is greater than the one found in the database\) \[[MP](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.z69iqvut58vb)\]\.

On the bright side, [*orchestration*](Part_1_Foundations/Arranging_communication.md#orchestration) is human\- and debugger\-friendly as it keeps consecutive actions close together in the code\. Therefore, synchronous interaction is the default mode of communication in many projects\.

</details>
<details>
<summary>

#### Notifications \(pub/sub\) and shared data
</summary>

A service may do something, publish a notification or write results to a shared datastore for other services to process, and forget about the task as it has completed its role\. [*Choreography*](Part_1_Foundations/Arranging_communication.md#choreography) is resource\-efficient, but you need to find and read multiple pieces of code which are spread out over several services to understand or debug the whole use case\.

</details>
<details>
<summary>

#### \(inexact\) No communication
</summary>

Finally, some kinds of services, namely [*device drivers*](#inexact-device-drivers) and [*Nanoservices*](#inexact-nanoservices-api-layer), never communicate with each other\. Strictly speaking, such services don’t make a system – instead, they are isolated *Monoliths* which are managed by a higher\-level component \(OS kernel for drivers, client for *Nanoservices*\)\.

Nevertheless, it is a fun fact that if the services don’t intercommunicate, the main drawbacks of the *Services* architecture disappear:

- There is no slow and error\-prone interservice communication \(they never communicate\!\)\.
- It’s not hard to debug multi\-service use cases \(there are no such scenarios\!\)\.
- The services don’t corrupt data on crash \(there are no distributed transactions\)\.


</details>
### Variants by size

Last but not least, the simplest classification of subdomain\-separated components is by their size:

<details>
<summary>

#### Whole subdomain: \(Sub\-\)Domain Services
</summary>

Each *Domain Service* \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] of [*Service\-Based Architecture*](#servicebased-architecture) \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] implements a whole subdomain\. It is the product of the full\-time work of a dedicated team\. A project is unlikely to have more than 10 of such services \(in part because the number of top\-level subdomains in any domain is usually limited\)\.

</details>
<details>
<summary>

#### Part of a subdomain: Microservices
</summary>

*Microservices* enthusiasts estimate the best size of a component of their architecture to be below a month of development by a single team\. That allows for a complete rewrite instead of refactoring in case the requirements change\. When a team completes one microservice it can start working on another, probably related, one while still maintaining its previous work\. A project is likely to contain from tens to few hundreds of microservices\.

</details>
<details>
<summary>

#### Class\-like: Actors
</summary>

An [*actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an object with a message\-based interface\. They are used correspondingly\. Though the size of an actor may vary, as does the size of an OOP class, it is still very likely to be written by a single programmer\.

</details>
<details>
<summary>

#### Single function: FaaS, Nanoservices
</summary>

A [*nanoservice*](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) is a single function \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\) usually deployed to a *serverless* provider\. Nanoservices are used as API method handlers or as building blocks for [*Pipelines*](Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\. 

</details>
### Variants by internal structure

A service is not necessarily monolithic inside\. Because a service is encapsulated from its users by its interface, it can have any kind of internal structure\. The most common cases, which can be intermixed together, are:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Subtypes of Services.png" alt="Subtypes of Services" width=100% align="middle"/>

<details>
<summary>

#### Monolithic service
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Monolithic.png" alt="Service - Monolithic" width=27% align="middle"/>

A *monolithic service* is a service with no definite internal structure, probably small enough to allow for complete rewrite instead of refactoring – the ideal of proponents of [*Microservices*](#microservices)\. It is simple & stupid to implement but relies on external sources of persistent data\. For example, *device drivers* and [*Actors*](#actors) usually get their \(persisted\) configuration during initialization\. A monolithic backend service may receive all the data it needs in incoming requests, via a query to another service, or by reading it from a [*Shared Database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture)\.

</details>
<details>
<summary>

#### Layered service
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Layered.png" alt="Service - Layered" width=83% align="middle"/>

A *layered service* is [divided into *layers*](Part_4_Fragmented_Metapatterns/Layered_Services.md#orchestrated-threelayered-services)\. This approach is very common both with backend *\(micro\-\)services*, where at least the database is separated from the business logic, and with *device drivers* in system programming, where hardware\-specific low\-level interrupt handlers and register access are separated from the main logic and high\-level OS interface\.

Layering provides all of the benefits from the [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) pattern, including support for [conflicting forces](Part_1_Foundations/Forces_asynchronicity_and_distribution.md#forces-asynchronicity-and-distribution), which may manifest, for example, as the ability to deploy the database to a dedicated server in backend or as a very low latency in the hardware\-facing layer of a device driver\.

Another benefit comes from the existence of the upper integration layer which may [orchestrate interactions with other services](Part_1_Foundations/Arranging_communication.md#mutual-orchestration), isolating the lower layers from external dependencies\.

</details>
<details>
<summary>

#### Hexagonal service
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Hexagonal.png" alt="Service - Hexagonal" width=100% align="middle"/>

A *hexagonal service* has its external dependencies isolated behind vendor\-agnostic interfaces\.

This is a real\-world application of [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) which both ensures that the business logic does not depend on specific technologies and protects from vendor lock\-in\. It is highly recommended for long\-lived projects\.

</details>
<details>
<summary>

#### Scaled service
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Scaled.png" alt="Service - Scaled" width=100% align="middle"/>

With *scaled services* there are multiple [*instances*](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of a service\. In most cases they [*share a database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) \(though sometimes the database may be [*sharded*](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) or [*replicated*](Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) together with the service that uses it\) and get their requests through a [*Load Balancer* or *Sharding Proxy*](Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler)\.

</details>
<details>
<summary>

#### Cell \(WSO2 definition\) \(service of services\), Domain \(Uber definition\), Cluster
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Cell.png" alt="Service - Cell" width=100% align="middle"/>

When a service is split into a set of subservices, it makes a [*Cell*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(WSO2 name\), [*Domain*](https://www.uber.com/blog/microservice-architecture/) \(Uber name\), or *Cluster* \[[DEDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\. All the incoming communication passes through a [*Cell Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) which encapsulates the *Cell* from its environment\. Outgoing communication may involve the *Cell Gateway* or dedicated [*Adapters*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(*Anticorruption Layer* \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\) A *Cell* may deploy its own [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) and/or [*share a database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) among its components\.

[*Cell\-Based Architecture*](Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) \([according to WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md), as opposed to [Amazon's alias](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) for [*Shards*](Part_2_Basic_Metapatterns/Shards.md#shards)\) appears when there is a need to recursively split a service, either because it grew too large or because it makes sense to use several incompatible technologies for its parts\. It may also be applied to group services if there are too many of them in the system\.

[*Domain\-Oriented Microservice Architecture*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#domainoriented-microservice-architecture-doma) \(DOMA\) is a [*SOA*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\-style layered system of *Cells*\.

</details>
### Examples

*Services* are pervasive among advanced architectures which either build around a layer of services that contains the bulk of the business logic \([*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy), [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) and [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\) or use small services as an extension of the main monolithic component \([*PlugIns*](Part_5_Implementation_Metapatterns/Plugins.md#plugins) and [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\)\. [*Polyglot Persistence*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence), [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) and [*Service\-Oriented Architecture*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) go all out partitioning the system into interconnected layers of services\. [*Hierarchy*](Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) and [*Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#mesh) require the services to implement or use a polymorphic interface to simplify the components that manage them\.

Examples of *Services* include:

<details>
<summary>

#### Service\-Based Architecture
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service-Based Architecture.png" alt="Service-Based Architecture" width=100% align="middle"/>

This is the simplest use of *Services* where each subdomain gets a dedicated component\. A *Service\-Based Architecture* \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] tends to consist of a few coarse\-grained services, some of which may [*share a database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and have little direct communication\. An [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) is often present as well\.

</details>
<details>
<summary>

#### Microservices
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Microservices" width=100% align="middle"/>

*Microservices* \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] are usually smaller than components of *Service\-Based Architecture* and feature multiple services per subdomain with strict decoupling: no [*Shared Database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), independent \(and often dynamic\) scaling and deployment\. Even [*orchestration*](Part_1_Foundations/Arranging_communication.md#orchestration) and distributed transactions \([*Sagas*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\) are considered to be a smell of bad design\.

*Microservices* fit loosely coupled domains with parts which [vary drastically](https://medium.com/swlh/stop-this-microservices-madness-8e4e0695805b) in both forces and technologies\. Any attempt to use them for an unfamiliar domain is [calling for trouble](https://martinfowler.com/bliki/MonolithFirst.html)\. Some authors insist that the “micro\-” means that a microservice should not be larger in scope than a couple of weeks of work for a programming team\. That allows rewriting one from scratch instead of refactoring\. Others assert that too high a granularity makes everything [overcomplicated](https://dwmkerr.com/the-death-of-microservice-madness-in-2018/)\. Such a diversity of opinions may mean that the applicability and the very definition of *Microservices* varies from domain to domain\.

This architecture usually relies on a [*Service Mesh*](Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh) for [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) where common functionality, like logging, is implemented in co\-located [*Sidecars*](Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\. A layer of [*Orchestrators*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(called *Integration Microservices*\) [may be present](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md), resulting in [*Cell\-Based Architecture*](Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) or [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.

*Dynamically scaled [Pools*](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of service instances are common thanks to the elasticity of hosting in a cloud\. Extreme elasticity requires [*Space\-Based Architecture*](Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture), which puts a [distributed in\-memory database](Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) node in each *Sidecar*\.

> Some authors [distinguish](https://medium.com/@ali.gelenler/architectural-styles-vs-architectural-patterns-7fab51713470) between *architectural patterns* and *architecture styles* \(*architectures*\) \[[FSA](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.d09ykbr4tzvn), [MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. The difference is similar to that between libraries and frameworks: you use a library or pattern \(e\.g\. division of a component into [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) or [*Services*](#services)\) when you think that it will help your needs, but you build your entire system according to the rules of a framework or style \(such as *Microservices* or [*Enterprise SOA*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa)\)\. This book does not accent that difference – instead, it boils down styles to combinations of patterns\.

</details>
<details>
<summary>

#### Actors
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Actors.png" alt="Actors" width=98% align="middle"/>

An [*actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an entity with private data and a public message queue\. They are like objects with the difference that actors communicate only by sending each other asynchronous messages\. The fact that a single execution thread may serve thousands of actors makes actor systems an extremely lightweight approach to asynchronous programming\. As an actor is usually single\-threaded, there is no place for *mutexes* and *deadlocks* in the code and it is possible to [replay events](https://martinfowler.com/eaaDev/EventSourcing.html)\. Non\-blocking [*Proactors*](Part_2_Basic_Metapatterns/Monolith.md#proactor-one-thread-many-tasks) are often used in [real\-time systems](Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.

*Actors* have long been used in telephony \(which is the domain where real\-time communication meets complex logic and low resources\) and with the invention of distributed runtime environments \(e\.g\. Erlang/OTP or Akka\) they found their place in messengers and banking which need to interconnect millions of users while providing personalized experience and history for everyone\. Every user gets an actor that represents them in the system by communicating both with other actors \(forming a kind of [*Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#mesh)\) and with the user’s client application\(s\)\.

If we apply a bit of generalization, we can deduce that any server or backend service is an actor because its data cannot be accessed from outside and asynchronous IP packets are its only means of communication\. Services of [*Event\-Driven Architecture*](Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) closely match this definition\.

> A [*deadlock*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) happens when several threads in a system wait for each other to release unique resources they have each taken\. As no thread involved in the *deadlock* can continue its operation, the system cannot complete its task\. A single\-threaded actor cannot *deadlock* because it does not contain multiple threads in the first place\.

</details>
<details>
<summary>

#### \(inexact\) Nanoservices \(API layer\)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Nanoservices - API Layer.png" alt="Nanoservices - API Layer" width=82% align="middle"/>

Though *Nanoservices* are defined by their size \(a single function\), not system topology, I want to mention a specific application from Diego Zanon’s book *Building Serverless Web Applications*\. That example is interesting because it comprises a single layer of isolated functions \(each providing a single API method\) which may share functionality by including code from a common repository\. As nanoservices of this kind never interact, the common drawbacks of *Services* \(poor debugging and high latency\) don’t apply to them\.

</details>
<details>
<summary>

#### \(inexact\) Device Drivers
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Drivers.png" alt="Drivers" width=100% align="middle"/>

An operating system must run efficiently with an unpredictable combination of hardware components, any of which can come from different manufacturers\. It is impossible to know all the combinations beforehand\. Thus it employs one service \(called *driver*\) per hardware device\. A driver *adapts* a manufacturer\- and model\-specific hardware interface to the generic interface of the OS *kernel*, allowing for the kernel to operate the hardware it controls without the detailed knowledge of the model\. Internally, a driver is usually [*layered*](Part_2_Basic_Metapatterns/Layers.md#embedded-systems):

- The lowest layer, called the [*Hardware Abstraction Layer*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(*HAL*\), provides a model\-independent interface for a whole family of devices from a manufacturer\. 
- The next layer of a driver is likely to contain manufacturer\-specific algorithms for efficient use of the hardware\.
- The third layer, if present, is probably busy with high\-level tasks which are common for all devices of the given type and may be implemented by the kernel programmers\.


The whole system of kernel, drivers, and user applications comprises the [*Microkernel*](Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) architecture which bridges resource consumers and resource providers\. As the drivers don’t need to coordinate themselves \(this is done by the kernel\), they don’t really make a system of *Services* and thus don’t have the corresponding drawbacks\.

</details>
### Evolutions

*Services* are subject to a wide array of evolutions, just like the other basic metapatterns\. These are summarized below and detailed in [Appendix E](Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions)\.

<details>
<summary>

#### Evolutions that add or remove services
</summary>

*Services* work well when each service matches a subdomain and is developed by a single team\. If those premises change, you’ll need to restructure the services:

- A new feature request may emerge outside of any of the existing subdomains, creating a new service, or a service may grow too large to be developed by a single team, calling for division\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services_ Split.png" alt="Services: Split" width=100% align="middle"/>

- Two services may become so strongly coupled that they fare better if merged together, or the entire system may need to be glued back into a [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) if the domain knowledge changes or if interservice communication strongly degrades performance\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services_ Merge.png" alt="Services: Merge" width=100% align="middle"/>

</details>
<details>
<summary>

#### Evolutions that add layers
</summary>

The most common modifications of a system of *Services* involve supplementary system\-wide layers which compensate for the inability of the services to [share](Part_6_Analytics/Comparison_of_architectural_patterns.md#sharing-functionality-or-data-among-services) anything among themselves:

- A [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) tracks all the deployed service instances\. It mediates the communication between them and may manage their scaling and failure recovery\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services add Middleware.png" alt="Services add Middleware" width=100% align="middle"/>

- [*Sidecars*](Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] of a [*Service Mesh*](Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh) make a virtual layer of shared libraries for the [*Microservices*](#microservices) it hosts\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Service Mesh.png" alt="Multifunctional - Service Mesh" width=100% align="middle"/>

- A [*Shared Database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) simplifies the initial phases of development and interservice communication and enables the use of *Services* in [data\-centric domains](Part_1_Foundations/Arranging_communication.md#shared-data)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services to Shared Database.png" alt="Services to Shared Database" width=100% align="middle"/>

- [*Proxies*](Part_3_Extension_Metapatterns/Proxy.md#proxy) stand between the system and its clients and take care of shared aspects that otherwise would need to be implemented by every service\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services add Proxy.png" alt="Services add Proxy" width=100% align="middle"/>

- An [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) is the single place where the high\-level logic of all use cases resides\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services use Orchestrator.png" alt="Services use Orchestrator" width=100% align="middle"/>

Those layers may also be consolidated into [*Combined Components*](Part_3_Extension_Metapatterns/Combined_Component.md#combined-component):

- [*Message Bus*](Part_3_Extension_Metapatterns/Combined_Component.md#message-bus) is a type of [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) that supports multiple protocols\.
- [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) combines [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(a kind of [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy)\) and [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.
- [*Event Mediator*](Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator) is an [*orchestrating](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\.
- [*Shared Event Store*](Part_3_Extension_Metapatterns/Combined_Component.md#persistent-event-log-shared-event-store) combines [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) and [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.
- [*Enterprise Service Bus \(ESB\)*](Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) is an [*orchestrating](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Message Bus*](Part_3_Extension_Metapatterns/Combined_Component.md#message-bus)\.
- [*Space\-Based Architecture*](Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture) employs all four layers: [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), and [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\.


</details>
<details>
<summary>

#### Evolutions of individual services
</summary>

Each service starts as either a [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) or as [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) and may undergo the corresponding evolutions:

- [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) help to reuse third\-party components \(e\.g\. a database\), organize the code, support conflicting forces and the upper layer of the service may [orchestrate other services](Part_1_Foundations/Arranging_communication.md#mutual-orchestration)\.
- A [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) is a service which is subdivided into several services that share an [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) and may [share a database](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and/or a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\. All of the components of a *Cell* are usually deployed together\. That helps when dealing with overgrown services without increasing the operational complexity of the system – but only if the *Cell*’s components are loosely coupled\.
- A service may use a [*Load Balancer*](Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) or a load balancing [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) to scale\. Its [*instances*](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) usually rely on a [*Shared Database*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) for persistence\.
- [*Polyglot Persistence*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) or [*CQRS*](Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs) may be used inside a service to improve the performance of its data layer\.
- [*CQRS Views*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] or a [*Query Service*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] help reconstruct the state of other services from *event sourcing*\.
- [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) isolates the business logic of the service from external dependencies\.
- In rare cases [*Plugins*](Part_5_Implementation_Metapatterns/Plugins.md#plugins) or [*Scripts*](Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) help to vary the behavior of a service\.


</details>
### Summary

*Services* deal with large projects by dividing them into subdomain\-aligned components of smaller sizes which can be handled by dedicated teams\. These may vary in technologies and quality attributes\. However, services have a hard time cooperating in anything, from sharing data to debugging, and come with an innate performance penalty\. There are a few options halfway between [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) and *Distributed Services* that have milder benefits and drawbacks\.

