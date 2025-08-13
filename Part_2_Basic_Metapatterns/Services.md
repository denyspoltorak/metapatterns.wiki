## Services

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Services.png" alt="Services" width=100% align="middle"/>

_Divide and conquer\._ Gain flexibility through decoupling subdomains\.

<ins>Known as:</ins> Services, Domain Services \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip) and [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5), but [not](../Part_6_Analytics/Ambiguous_patterns.md#domain-services) [DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.

<ins>Variants:</ins> [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) has a dedicated chapter\. Many modifications are listed in the [Evolutions section](#evolutions)\.

By isolation:

- Synchronous modules: [Modular Monolith](https://medium.com/design-microservices-architecture-with-patterns/microservices-killer-modular-monolithic-architecture-ac83814f6862) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] \(Modulith\),
- Asynchronous modules: [Modular Monolith](https://medium.com/design-microservices-architecture-with-patterns/microservices-killer-modular-monolithic-architecture-ac83814f6862) \(Modulith\) / [Embedded Actors](https://medium.com/itnext/introduction-to-software-architecture-with-actors-part-1-89de6000e0d3),
- Multiple processes,
- Distributed runtime: [Function as a Service](https://www.bmc.com/blogs/serverless-faas/) \(FaaS\) \(including [Nanoservices](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22)\) / [Backend Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- Distributed services: Service\-Based Architecture \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Space\-Based Architecture \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Microservices\.


By communication:

- Direct method calls,
- [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)s and commands \(request/confirm pairs\),
- Notifications \(pub/sub\) and shared data,
- \(inexact\) No communication\.


By size:

- Whole subdomain: Domain Services \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Part of a subdomain: Microservices,
- Class\-like: [Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- Single function: [FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [Nanoservices](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22)\.


By internal structure:

- Monolithic service,
- Layered service,
- Hexagonal service,
- Scaled service,
- Cell \([WSO2 definition](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md)\) \(service of services\) / Domain \([Uber definition](https://www.uber.com/blog/microservice-architecture/)\) / Cluster \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\.


Examples:

- Service\-Based Architecture \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip) but [not](../Part_6_Analytics/Ambiguous_patterns.md#servicebased-architecture) [DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\],
- Microservices \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- [Actors](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86),
- \(inexact\) Nanoservices \(API layer\),
- \(inexact\) Device Drivers\.


<ins>Structure:</ins> A component per subdomain\.

<ins>Type:</ins> Main\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Supports large codebases | Global use cases are hard to debug |
| Multiple development teams and technologies | Poor latency in global use cases |
| Forces may vary by subdomain | No good way to share state between services |
|  | The domain structure should never change |
|  | Operational complexity |


<ins>References:</ins> \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] has a chapter on _Service\-Based Architecture_; \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is dedicated to _Microservices_\.

Splitting a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) by _subdomain_ allows for mostly independent properties, development, and deployment of the resulting components\. However, for the system to benefit from the division, the subdomains must be loosely coupled and, ideally, of comparable size\. In that case the partitioning can reduce complexity of the project’s code by cutting accidental dependencies between the subdomains\. Moreover, if one of the resulting services grows unmanageably large, it can often be further partitioned by sub\-subdomains to form a [_Cell_](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\. This flexibility is paid for through the complexity and performance of use cases which involve multiple subdomains\. Another issue to remember is that boundaries between services are [nearly impossible](https://martinfowler.com/bliki/MonolithFirst.html) to move at later project stages as the services grow to vary in technologies and implementation styles, thus separation into services assumes perfect practical knowledge of the domain and relatively stable requirements\.

> [Research](https://www.qsm.com/team-size-can-be-key-successful-software-project) shows that when more than five programmers work on the same subject, their performance degrades\. Therefore, if we want our employees to be efficient, they should be grouped into small teams and each team should be given ownership of a dedicated component\.

<details>
<summary>#### Performance</summary>

Interservice communication is relatively slow and resource\-consuming, therefore it should be kept to a minimum\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Services.png" alt="Services" width=100% align="middle"/>

The perfect case is when a single service has enough authority to answer a client’s request or process an event\. That case should not be that rare as a service covers a whole subdomain while subdomains are expected to be loosely coupled \(by definition\)\.

Worse is when an event starts a chain reaction throughout the system, likely looping back a response to the original service or changing the target state of another controlled subsystem\.

In the slowest scenario a service needs to synchronize its state with multiple other services, usually via _locks_ and _distributed transactions_\.

Multiple [instances](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of an individual service may be deployed to improve throughput of the system\. However, such a case will likely need a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) or [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) to distribute interservice requests among the instances and a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) to store and synchronize any non\-shardable \(accessed by several instances\) state\.

</details>
<details>
<summary>#### Dependencies</summary>

When we see a service to _request_ help from other services and then receive the results \(in a _confirmation_ message\), that service [_orchestrates_](../Part_1_Foundations/Arranging_communication.md#orchestration) the services it uses\. Services often orchestrate each other because the subdomain a service is dedicated to is not independent of other subdomains\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-1.png" alt="Services-1" width=100% align="middle"/>

Another way for services to communicate is [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography) – when a service sends a _command_ or publishes a _notification_ and does not expect any response\. This is characteristic of [_Pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) which are covered in the next chapter\. Right now we should note that orchestration and choreography may be intermixed, in which case a service depends on all the services it uses or subscribes to\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-2.png" alt="Services-2" width=100% align="middle"/>

If the system relies on notifications \(services publish _domain events_\), it is possible to avoid interservice _queries_ \(pairs of a _read_ request and confirmation with the data retrieved\) by aggregating data from notifications in a [_CQRS_ \(or _materialized_\) _View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], which can reside [in memory](https://martinfowler.com/bliki/MemoryImage.html) or in a database\. Views can be planted inside every service that needs data owned by other services or can be gathered into a dedicated [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. Though the main goal of _CQRS Views_ is to resolve distributed joins from databases of multiple services, they also help [remove dependencies](../Part_6_Analytics/Comparison_of_architectural_patterns.md#query-olap-systems) in the code of services and optimize out interservice queries, simplifying APIs and improving performance\. Further examples will be discussed in the chapter on [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-3.png" alt="Services-3" width=100% align="middle"/>

In general, a large service should wrap its dependencies with an [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], following the ideas of [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\. The layer consists of _Adapters_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] between the internal domain model of the service and the APIs of the components it uses\. The _Adapters_ isolate the business logic from the external environment, granting that no change in the interface of an external service or library may ever take much work to support on the side of the team that writes our business logic as all the ensuing updates are limited to a small adapter\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Services-4.png" alt="Services-4" width=100% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Services_ are <ins>good</ins> for:

- _Large projects\._ With multiple services developed independently, a project may grow well above 1 000 000 lines of code and still be comfortable to work on as every team needs to know only the medium\-sized component it owns\.
- _Specialized teams\._ Each service would often be written and supported by a dedicated team that invests its time in learning its subdomain\. This way no one needs to have a detailed knowledge of the full set of requirements, which is next to impossible in large domains\.
- _Varied forces_\. In system and embedded programming, components of wildly varying behaviors need to be managed\. Each of them is controlled by a dedicated service \(called _driver_\) which adapts to the specifics of the managed subsystem\.
- _Flexible scaling\._ Some services may be under more load than others\. It makes sense to deploy multiple instances of heavily loaded services\.


_Services_ <ins>should be avoided</ins> in:

- _Cohesive domains\._ If everything strongly depends on everything, any attempt to cut the knot with interfaces is going to [make things worse](../Part_1_Foundations/Modules_and_complexity.md#coupling-and-cohesion) unless the project is already dying because of its huge codebase, in which case you have nothing to lose\.
- _Unfamiliar domains_\. If you don’t understand the intricacies of the system you are going to build, you may [misalign the interfaces](https://martinfowler.com/bliki/MonolithFirst.html) and, by the time that the mistakes come to light, the architecture will be too hard to change \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\. The coupled _Services_ you get may actually be worse than a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith)\.
- _Quick start_\. It takes effort to design good interfaces and contracts for _Services_ and managing multiple deployment units is not free of trouble\. Debugging will be an issue\.
- _Low latency_\. If the system as a whole needs to react to events in real time, complex services should be avoided\. Nevertheless, an individual service can provide low latency for local use cases \(when a single service has enough authority to react to the incoming event\), wherefore [simple non\-blocking actors](#asynchronous-modules-modular-monolith-modulith-embedded-actors) are widely used in [control software](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Services.png" alt="Services" width=100% align="middle"/>

- Division by subdomain can be applied to [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) to form [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) \(layers of services\); to [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), or [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) to make [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff); to a [\(shared\) database](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) resulting in [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.
- Services can be extended with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), or [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.
- Each service can be implemented by [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) \(making a [_layered service_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)\), [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture), or a [_Cell_](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.


</details>
### Variants by isolation

Division by subdomain is so commonplace and varied that no universal terminology emerged over the years\. Below is my summary, in no way complete, of several ways such systems vary\. Each section lists the well\-known architectures it applies to\.

First and foremost, there are multiple grades between a cohesive [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) and distributed _Services_\. You should choose incrementally when to stop because the benefits of these next stages \(color\-coded below\) may not outweigh their drawbacks for your project\.

> I review here only the most common options while a few more esoteric architectures are found in [Volodymyr Pavlyshyn’s overview](https://volodymyrpavlyshyn.medium.com/monoliths-microlith-moduliths-self-contained-systems-a-system-of-systems-nano-services-cf3e9e1869c0)\. 

<details>
<summary>#### Synchronous modules: Modular Monolith \(Modulith\)</summary>

The first stage to take when designing a large project is the division of the codebase into loosely coupled modules that match subdomains \(_bounded contexts_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\)\. If successful, that parallelizes development to a team per module while the entire application still runs in a single process, thus it stays easy to debug, the modules can share data, and any crash kills the whole system \(you don’t need to take care of partial failures\)\. You pay by establishing boundaries which will not be easy to move in the future\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| <span style="color:green">Multi\-team development</span> | <span style="color:red">Subdomain boundaries are settled</span> |


</details>
<details>
<summary>#### Asynchronous modules: Modular Monolith \(Modulith\), Embedded Actors</summary>

The next stage is separating the modules’ execution threads and data\. Each module becomes a kind of [_actor_](https://en.wikipedia.org/wiki/Actor_model) that communicates with other components through messaging\. Now your modules don’t block each other’s execution and you can [replay events](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) at the cost of nightmarish debugging and no clean way to share data between or synchronize the state of the components\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Multi\-team development | Subdomain boundaries are settled |
| <span style="color:green">Event replay</span> | <span style="color:red">No good way to share data or synchronize state</span> |
| <span style="color:green">Some independence of module qualities</span> | <span style="color:red">Hard to debug</span> |


</details>
<details>
<summary>#### Multiple processes</summary>

There is also the option of running system components as separate binaries which lets them vary in technologies, allows for granular updates, and addresses stability \(a web browser does not stop when one of its tabs crashes\)\. But it adds a whole dimension of error recovery and partially executed scenarios\. Moreover, divergency of technologies makes moving pieces of code between the services impossible\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Multi\-team development | Subdomain boundaries are <span style="color:red">frozen</span> |
| Event replay | No good way to share data or synchronize state |
| Independence of component qualities <span style="color:green">and technologies</span> | Hard to debug |
| <span style="color:green">Single\-component updates</span> | <span style="color:red">Needs error recovery routines</span> |
| <span style="color:green">Software fault isolation</span> | <span style="color:red">Data inconsistencies after partial crashes</span> |
| <span style="color:green">Limited granular scalability</span> |  |


</details>
<details>
<summary>#### Distributed runtime: Function as a Service \(FaaS\) \(including Nanoservices\), Backend Actors</summary>

Modern distributed [runtimes](https://en.wikipedia.org/wiki/Runtime_system) create a virtual namespace that may be deployed on a single machine or over a network\. They may redistribute running components over servers in a way to minimize network communication and may offer distributed debugging\. With [_Actors_](https://en.wikipedia.org/wiki/Actor_model), if one of them crashes, that generates a message to another actor which may decide on how to handle the error\. The convenience of using a runtime has the dark side of vendor lock\-in\.

| _Benefits_ | _Drawbacks_ |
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
<summary>#### Distributed services: Service\-Based Architecture, Space\-Based Architecture, Microservices</summary>

Fully autonomous services run on dedicated servers or virtual machines\. This way you employ resources of multiple servers, but the communication between them is both unstable \(requests may be lost, reordered or duplicated\) and slow and debugging tends to be very hard\. [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\-based \([_Microservices_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) and [_Space\-Based_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture)\) architectures provide dynamic scaling under load\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No ~<span style="color:red">good</span>~ way to share data or synchronize state |
| Independence of component qualities and technologies | <span style="color:red">Very</span> hard to debug |
| Single\-component updates | Needs error recovery routines |
| <span style="color:green">Full</span> fault isolation | Data inconsistencies after partial crashes |
| <span style="color:green">Full \(dynamic for _Mesh_\)</span> granular scalability | <span style="color:red">High communication overhead</span> |


</details>
### Variants by communication

Services also differ in the way they communicate which influences some of their properties:

<details>
<summary>#### Direct method calls</summary>

When components run inside the same process and share execution threads, one component can call another\. That is blazingly fast and efficient, but you should take care to protect the module’s state from simultaneous access by multiple threads \(and yes, [_deadlocks_](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) do happen in practice\)\. Moreover, it is hard to know what the module you call is going to call in its turn, while you are waiting on it – thus no matter how much you optimize your code, its performance depends on that of other components, often in subtle ways\.

</details>
<details>
<summary>#### RPCs and commands \(request/confirm pairs\)</summary>

If a service [calls into another service](https://en.wikipedia.org/wiki/Remote_procedure_call) or requests it to act and return results \(this is how method calls are implemented in distributed systems\) it has to store the state of the scenario it is executing for the duration of the call \(until the confirmation message is received\)\. That uses resources: the stored state is kept in RAM and the interruption and resumption of the execution wastes CPU cycles on context switch and on the resulting cache misses\. Blocked threads are especially heavy while coroutines or fibers are more lightweight but are still not free\.

Another trouble with distributed systems comes from error recovery: if your component did not receive a timely response, you don’t know if your request was \(or is being, or will be\) executed by its target – and you need to be really careful about possible data corruption if you retry it and it is executed twice \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\.

> If a request is duplicated \(as a slow network, overloaded service, or lost confirmation may cause a retry\), it is important to make sure that the second \(or parallel\) execution of the request does not change the system’s data\. This is achieved either by using [_idempotent_](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples) logic \(which is based on assignment instead of increasing or decreasing values in place\), or by writing the id of the last processed message to the database \(and checking that the incoming message’s id is greater than the one found in the database\) \[[MP](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.z69iqvut58vb)\]\.

On the bright side, [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) is human\- and debugger\-friendly as it keeps consecutive actions close together in the code\. Therefore, synchronous interaction is the default mode of communication in many projects\.

</details>
<details>
<summary>#### Notifications \(pub/sub\) and shared data</summary>

A service may do something, publish a notification or write results to a shared datastore for other services to process, and forget about the task as it has completed its role\. [_Choreography_](../Part_1_Foundations/Arranging_communication.md#choreography) is resource\-efficient, but you need to find and read multiple pieces of code which are spread out over several services to understand or debug the whole use case\.

</details>
<details>
<summary>#### \(inexact\) No communication</summary>

Finally, some kinds of services, namely [_device drivers_](#inexact-device-drivers) and [_Nanoservices_](#inexact-nanoservices-api-layer), never communicate with each other\. Strictly speaking, such services don’t make a system – instead, they are isolated _Monoliths_ which are managed by a higher\-level component \(OS kernel for drivers, client for _Nanoservices_\)\.

Nevertheless, it is a fun fact that if the services don’t intercommunicate, the main drawbacks of the _Services_ architecture disappear:

- There is no slow and error\-prone interservice communication \(they never communicate\!\)\.
- It’s not hard to debug multi\-service use cases \(there are no such scenarios\!\)\.
- The services don’t corrupt data on crash \(there are no distributed transactions\)\.


</details>
### Variants by size

Last but not least, the simplest classification of subdomain\-separated components is by their size:

<details>
<summary>#### Whole subdomain: \(Sub\-\)Domain Services</summary>

Each _Domain Service_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] of [_Service\-Based Architecture_](#servicebased-architecture) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] implements a whole subdomain\. It is the product of the full\-time work of a dedicated team\. A project is unlikely to have more than 10 of such services \(in part because the number of top\-level subdomains in any domain is usually limited\)\.

</details>
<details>
<summary>#### Part of a subdomain: Microservices</summary>

_Microservices_ enthusiasts estimate the best size of a component of their architecture to be below a month of development by a single team\. That allows for a complete rewrite instead of refactoring in case the requirements change\. When a team completes one microservice it can start working on another, probably related, one while still maintaining its previous work\. A project is likely to contain from tens to few hundreds of microservices\.

</details>
<details>
<summary>#### Class\-like: Actors</summary>

An [_actor_](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an object with a message\-based interface\. They are used correspondingly\. Though the size of an actor may vary, as does the size of an OOP class, it is still very likely to be written by a single programmer\.

</details>
<details>
<summary>#### Single function: FaaS, Nanoservices</summary>

A [_nanoservice_](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) is a single function \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\) usually deployed to a _serverless_ provider\. Nanoservices are used as API method handlers or as building blocks for [_Pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\. 

</details>
### Variants by internal structure

A service is not necessarily monolithic inside\. Because a service is encapsulated from its users by its interface, it can have any kind of internal structure\. The most common cases, which can be intermixed together, are:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Subtypes of Services.png" alt="Subtypes of Services" width=100% align="middle"/>

<details>
<summary>#### Monolithic service</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Monolithic.png" alt="Service - Monolithic" width=27% align="middle"/>

A _monolithic service_ is a service with no definite internal structure, probably small enough to allow for complete rewrite instead of refactoring – the ideal of proponents of [_Microservices_](#microservices)\. It is simple & stupid to implement but relies on external sources of persistent data\. For example, _device drivers_ and [_Actors_](#actors) usually get their \(persisted\) configuration during initialization\. A monolithic backend service may receive all the data it needs in incoming requests, via a query to another service, or by reading it from a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture)\.

</details>
<details>
<summary>#### Layered service</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Layered.png" alt="Service - Layered" width=83% align="middle"/>

A _layered service_ is [divided into _layers_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#orchestrated-threelayered-services)\. This approach is very common both with backend _\(micro\-\)services_, where at least the database is separated from the business logic, and with _device drivers_ in system programming, where hardware\-specific low\-level interrupt handlers and register access are separated from the main logic and high\-level OS interface\.

Layering provides all of the benefits from the [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) pattern, including support for [conflicting forces](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#forces-asynchronicity-and-distribution), which may manifest, for example, as the ability to deploy the database to a dedicated server in backend or as a very low latency in the hardware\-facing layer of a device driver\.

Another benefit comes from the existence of the upper integration layer which may [orchestrate interactions with other services](../Part_1_Foundations/Arranging_communication.md#mutual-orchestration), isolating the lower layers from external dependencies\.

</details>
<details>
<summary>#### Hexagonal service</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Hexagonal.png" alt="Service - Hexagonal" width=100% align="middle"/>

A _hexagonal service_ has its external dependencies isolated behind vendor\-agnostic interfaces\.

This is a real\-world application of [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) which both ensures that the business logic does not depend on specific technologies and protects from vendor lock\-in\. It is highly recommended for long\-lived projects\.

</details>
<details>
<summary>#### Scaled service</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Scaled.png" alt="Service - Scaled" width=100% align="middle"/>

With _scaled services_ there are multiple [_instances_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of a service\. In most cases they [_share a database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) \(though sometimes the database may be [_sharded_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) or [_replicated_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) together with the service that uses it\) and get their requests through a [_Load Balancer_ or _Sharding Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler)\.

</details>
<details>
<summary>#### Cell \(WSO2 definition\) \(service of services\), Domain \(Uber definition\), Cluster</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service - Cell.png" alt="Service - Cell" width=100% align="middle"/>

When a service is split into a set of subservices, it makes a [_Cell_](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(WSO2 name\), [_Domain_](https://www.uber.com/blog/microservice-architecture/) \(Uber name\), or _Cluster_ \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\]\. All the incoming communication passes through a [_Cell Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) which encapsulates the _Cell_ from its environment\. Outgoing communication may involve the _Cell Gateway_ or dedicated [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(_Anticorruption Layer_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\) A _Cell_ may deploy its own [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) and/or [_share a database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) among its components\.

[_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) \([according to WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md), as opposed to [Amazon's alias](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) for [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\) appears when there is a need to recursively split a service, either because it grew too large or because it makes sense to use several incompatible technologies for its parts\. It may also be applied to group services if there are too many of them in the system\.

[_Domain\-Oriented Microservice Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#domainoriented-microservice-architecture-doma) \(DOMA\) is a [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\-style layered system of _Cells_\.

</details>
### Examples

_Services_ are pervasive among advanced architectures which either build around a layer of services that contains the bulk of the business logic \([_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) and [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\) or use small services as an extension of the main monolithic component \([_PlugIns_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) and [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\)\. [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence), [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) and [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) go all out partitioning the system into interconnected layers of services\. [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) and [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) require the services to implement or use a polymorphic interface to simplify the components that manage them\.

Examples of _Services_ include:

<details>
<summary>#### Service\-Based Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Service-Based Architecture.png" alt="Service-Based Architecture" width=100% align="middle"/>

This is the simplest use of _Services_ where each subdomain gets a dedicated component\. A _Service\-Based Architecture_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] tends to consist of a few coarse\-grained services, some of which may [_share a database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and have little direct communication\. An [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) is often present as well\.

</details>
<details>
<summary>#### Microservices</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Microservices" width=100% align="middle"/>

_Microservices_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] are usually smaller than components of _Service\-Based Architecture_ and feature multiple services per subdomain with strict decoupling: no [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), independent \(and often dynamic\) scaling and deployment\. Even [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) and distributed transactions \([_Sagas_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\) are considered to be a smell of bad design\.

_Microservices_ fit loosely coupled domains with parts which [vary drastically](https://medium.com/swlh/stop-this-microservices-madness-8e4e0695805b) in both forces and technologies\. Any attempt to use them for an unfamiliar domain is [calling for trouble](https://martinfowler.com/bliki/MonolithFirst.html)\. Some authors insist that the “micro\-” means that a microservice should not be larger in scope than a couple of weeks of work for a programming team\. That allows rewriting one from scratch instead of refactoring\. Others assert that too high a granularity makes everything [overcomplicated](https://dwmkerr.com/the-death-of-microservice-madness-in-2018/)\. Such a diversity of opinions may mean that the applicability and the very definition of _Microservices_ varies from domain to domain\.

This architecture usually relies on a [_Service Mesh_](../Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh) for [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) where common functionality, like logging, is implemented in co\-located [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\. A layer of [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(called _Integration Microservices_\) [may be present](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md), resulting in [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) or [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.

_Dynamically scaled [Pools_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of service instances are common thanks to the elasticity of hosting in a cloud\. Extreme elasticity requires [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture), which puts a [distributed in\-memory database](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) node in each _Sidecar_\.

> Some authors [distinguish](https://medium.com/@ali.gelenler/architectural-styles-vs-architectural-patterns-7fab51713470) between _architectural patterns_ and _architecture styles_ \(_architectures_\) \[[FSA](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.d09ykbr4tzvn), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. The difference is similar to that between libraries and frameworks: you use a library or pattern \(e\.g\. division of a component into [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or [_Services_](#services)\) when you think that it will help your needs, but you build your entire system according to the rules of a framework or style \(such as _Microservices_ or [_Enterprise SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa)\)\. This book does not accent that difference – instead, it boils down styles to combinations of patterns\.

</details>
<details>
<summary>#### Actors</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Actors.png" alt="Actors" width=98% align="middle"/>

An [_actor_](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an entity with private data and a public message queue\. They are like objects with the difference that actors communicate only by sending each other asynchronous messages\. The fact that a single execution thread may serve thousands of actors makes actor systems an extremely lightweight approach to asynchronous programming\. As an actor is usually single\-threaded, there is no place for _mutexes_ and _deadlocks_ in the code and it is possible to [replay events](https://martinfowler.com/eaaDev/EventSourcing.html)\. Non\-blocking [_Proactors_](../Part_2_Basic_Metapatterns/Monolith.md#proactor-one-thread-many-tasks) are often used in [real\-time systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.

_Actors_ have long been used in telephony \(which is the domain where real\-time communication meets complex logic and low resources\) and with the invention of distributed runtime environments \(e\.g\. Erlang/OTP or Akka\) they found their place in messengers and banking which need to interconnect millions of users while providing personalized experience and history for everyone\. Every user gets an actor that represents them in the system by communicating both with other actors \(forming a kind of [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\) and with the user’s client application\(s\)\.

If we apply a bit of generalization, we can deduce that any server or backend service is an actor because its data cannot be accessed from outside and asynchronous IP packets are its only means of communication\. Services of [_Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) closely match this definition\.

> A [_deadlock_](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) happens when several threads in a system wait for each other to release unique resources they have each taken\. As no thread involved in the _deadlock_ can continue its operation, the system cannot complete its task\. A single\-threaded actor cannot _deadlock_ because it does not contain multiple threads in the first place\.

</details>
<details>
<summary>#### \(inexact\) Nanoservices \(API layer\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Nanoservices - API Layer.png" alt="Nanoservices - API Layer" width=82% align="middle"/>

Though _Nanoservices_ are defined by their size \(a single function\), not system topology, I want to mention a specific application from Diego Zanon’s book _Building Serverless Web Applications_\. That example is interesting because it comprises a single layer of isolated functions \(each providing a single API method\) which may share functionality by including code from a common repository\. As nanoservices of this kind never interact, the common drawbacks of _Services_ \(poor debugging and high latency\) don’t apply to them\.

</details>
<details>
<summary>#### \(inexact\) Device Drivers</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Drivers.png" alt="Drivers" width=100% align="middle"/>

An operating system must run efficiently with an unpredictable combination of hardware components, any of which can come from different manufacturers\. It is impossible to know all the combinations beforehand\. Thus it employs one service \(called _driver_\) per hardware device\. A driver _adapts_ a manufacturer\- and model\-specific hardware interface to the generic interface of the OS _kernel_, allowing for the kernel to operate the hardware it controls without the detailed knowledge of the model\. Internally, a driver is usually [_layered_](../Part_2_Basic_Metapatterns/Layers.md#embedded-systems):

- The lowest layer, called the [_Hardware Abstraction Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(_HAL_\), provides a model\-independent interface for a whole family of devices from a manufacturer\. 
- The next layer of a driver is likely to contain manufacturer\-specific algorithms for efficient use of the hardware\.
- The third layer, if present, is probably busy with high\-level tasks which are common for all devices of the given type and may be implemented by the kernel programmers\.


The whole system of kernel, drivers, and user applications comprises the [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) architecture which bridges resource consumers and resource providers\. As the drivers don’t need to coordinate themselves \(this is done by the kernel\), they don’t really make a system of _Services_ and thus don’t have the corresponding drawbacks\.

</details>
### Evolutions

_Services_ are subject to a wide array of evolutions, just like the other basic metapatterns\. These are summarized below and detailed in [Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions)\.

<details>
<summary>#### Evolutions that add or remove services</summary>

_Services_ work well when each service matches a subdomain and is developed by a single team\. If those premises change, you’ll need to restructure the services:

- A new feature request may emerge outside of any of the existing subdomains, creating a new service, or a service may grow too large to be developed by a single team, calling for division\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services_ Split.png" alt="Services: Split" width=100% align="middle"/>

- Two services may become so strongly coupled that they fare better if merged together, or the entire system may need to be glued back into a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) if the domain knowledge changes or if interservice communication strongly degrades performance\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services_ Merge.png" alt="Services: Merge" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions that add layers</summary>

The most common modifications of a system of _Services_ involve supplementary system\-wide layers which compensate for the inability of the services to [share](../Part_6_Analytics/Comparison_of_architectural_patterns.md#sharing-functionality-or-data-among-services) anything among themselves:

- A [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) tracks all the deployed service instances\. It mediates the communication between them and may manage their scaling and failure recovery\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services add Middleware.png" alt="Services add Middleware" width=100% align="middle"/>

- [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] of a [_Service Mesh_](../Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh) make a virtual layer of shared libraries for the [_Microservices_](#microservices) it hosts\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Service Mesh.png" alt="Multifunctional - Service Mesh" width=100% align="middle"/>

- A [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) simplifies the initial phases of development and interservice communication and enables the use of _Services_ in [data\-centric domains](../Part_1_Foundations/Arranging_communication.md#shared-data)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services to Shared Database.png" alt="Services to Shared Database" width=100% align="middle"/>

- [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) stand between the system and its clients and take care of shared aspects that otherwise would need to be implemented by every service\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services add Proxy.png" alt="Services add Proxy" width=100% align="middle"/>

- An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) is the single place where the high\-level logic of all use cases resides\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Services use Orchestrator.png" alt="Services use Orchestrator" width=100% align="middle"/>

Those layers may also be consolidated into [_Combined Components_](../Part_3_Extension_Metapatterns/Combined_Component.md#combined-component):

- [_Message Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#message-bus) is a type of [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) that supports multiple protocols\.
- [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) combines [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(a kind of [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\) and [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.
- [_Event Mediator_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator) is an [_orchestrating](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.
- [_Shared Event Store_](../Part_3_Extension_Metapatterns/Combined_Component.md#persistent-event-log-shared-event-store) combines [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) and [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.
- [_Enterprise Service Bus \(ESB\)_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) is an [_orchestrating](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) [Message Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#message-bus)\.
- [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture) employs all four layers: [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), and [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.


</details>
<details>
<summary>#### Evolutions of individual services</summary>

Each service starts as either a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or as [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and may undergo the corresponding evolutions:

- [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) help to reuse third\-party components \(e\.g\. a database\), organize the code, support conflicting forces and the upper layer of the service may [orchestrate other services](../Part_1_Foundations/Arranging_communication.md#mutual-orchestration)\.
- A [_Cell_](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) is a service which is subdivided into several services that share an [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) and may [share a database](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and/or a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\. All of the components of a _Cell_ are usually deployed together\. That helps when dealing with overgrown services without increasing the operational complexity of the system – but only if the _Cell_’s components are loosely coupled\.
- A service may use a [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) or a load balancing [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) to scale\. Its [_instances_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) usually rely on a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) for persistence\.
- [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) or [_CQRS_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs) may be used inside a service to improve the performance of its data layer\.
- [_CQRS Views_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] or a [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] help reconstruct the state of other services from _event sourcing_\.
- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) isolates the business logic of the service from external dependencies\.
- In rare cases [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) or [_Scripts_](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) help to vary the behavior of a service\.


</details>
### Summary

_Services_ deal with large projects by dividing them into subdomain\-aligned components of smaller sizes which can be handled by dedicated teams\. These may vary in technologies and quality attributes\. However, services have a hard time cooperating in anything, from sharing data to debugging, and come with an innate performance penalty\. There are a few options halfway between [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) and _Distributed Services_ that have milder benefits and drawbacks\.

