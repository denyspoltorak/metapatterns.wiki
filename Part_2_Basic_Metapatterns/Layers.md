## Layers

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Layers.png" alt="Layers" width=100% align="middle"/>

_Yet another layer of indirection\._ Don’t mix the business logic and implementation details\.

<ins>Known as:</ins> Layers \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\], Layered Architecture \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\], Multitier Architecture, and N\-tier Architecture \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\.

<ins>Variants:</ins> Open or closed, the number of layers\.

By isolation:

- Synchronous layers / Layered Monolith \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Asynchronous layers,
- A process per layer,
- Distributed tiers\.


Examples:

- Domain\-Driven Design \(DDD\) Layers \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\],
- Three\-Tier Architecture,
- Embedded Systems\.


<ins>Structure:</ins> A component per level of abstractness\.

<ins>Type:</ins> Main, implementation\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Rapid start for development | Quickly deteriorates as the project grows |
| Easy debugging | Hard to develop with more than a few teams |
| Good performance | Does not solve force conflicts between subdomains |
| Development teams may specialize |  |
| Business logic is encapsulated |  |
| Allows resolution of conflicting forces |  |
| Deployment to dedicated hardware |  |
| Layers with no business logic are reusable |  |


<ins>References:</ins> \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] and \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] discuss layered software in depth; \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] promotes the layered style; most of the architectures in Herberto Graça’s [Software Architecture Chronicles](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/) are layered\. The Wiki has a reasonably [good article](https://en.wikipedia.org/wiki/Multitier_architecture)\.

_Layering_ a system creates interfaces between its levels of abstractness \(high\-level use cases, lower\-level domain logic, infrastructure\) while also retaining monolithic cohesiveness within each of the levels\. That allows both for easy debugging inside each individual layer \(no need to jump into another programming language or re\-attach the debugger to a remote server\) and enough flexibility to have a dedicated development team, tools, deployment, and scaling policies for each\. Though layered code is slightly better than that of [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), thanks to the separation of concerns, one of the upper \(business logic\) layers may nonetheless grow too large for efficient development\.

Splitting a system into layers tends to resolve conflicts of forces between its abstract and optimized parts: the top\-level business logic changes rapidly and does not require much optimization \(as its methods are called infrequently\), thus it can be written in a high\-level programming language\. In contrast, infrastructure, which is called thousands of times per second, has stable workflows but must be thoroughly optimized and extremely well tested\.

Many patterns have one or more of their layers split by subdomain, resulting in a layer of _services_\. That causes no penalties as long as the services are completely independent \(the original layer had zero coupling between its subdomains\), which happens if each of them deals with a separate subset of requests \(as in [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\) or is choreographed by an upper layer \(as in [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence), [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) or [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\) which boils down to the same “separate subset of subrequests” under the hood\. However, if the services which form a layer need to intercommunicate, you immediately get a whole set of troubles with debugging, sharing data, and performance characteristic of the [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) architecture\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Misc/Layers of Services.png" alt="Layers of Services" width=100% align="middle"/>

> Thanks to its substantial benefits and minor drawbacks, and the many evolutions it supports, _Layers_ became the default architecture for starting new projects\. 

<details>
<summary>#### Performance</summary>

The performance of a layered system is shaped by two factors:

- Communication between layers is slower than within a layer\. Components of a layer may access each other’s data directly, while accessing another layer involves data transformation \(as interfaces tend to operate generic data structures\), serialization, and often IPC or networking\.
- The frequency and granularity of events or actions increases as we move from the upper more abstract layers to lower\-level components that interface an OS or hardware\.


> An ideal component should be replaceable and reusable\. As soon as a component exposes details of its implementation, such as workflows or data types, in its interface, it becomes incompatible with other possible implementations, and its interface may even see major changes as the internals of the component evolve\. Therefore, well\-behaving components tend to have their interfaces written in most generic terms, which requires inputs to be transformed to their internal formats and thus penalizes performance\. 

There is a number of optimizations to skip interlayer calls:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layers-caching.png" alt="Layers-caching" width=100% align="middle"/>

_Caching_: an upper layer tends to _model_ \(cache last known state of\) the layers below it\. This way it can behave as if it knew the state of the whole system without querying the actual state from the hardware below all the layers\. Such an approach is universal for [_control software_](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\. For example, a network monitoring suite shows you the last known state of all the components it observes without actually querying them – it is subscribed to notifications and remembers what each device has previously reported\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layers-aggregation.png" alt="Layers-aggregation" width=100% align="middle"/>

_Aggregation_: a lower layer collects multiple events before notifying the layer above it to avoid being overly chatty\. An example is an [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) field gateway that collects data from all the sensors in the building and sends it in a single report to the server\. Or consider a data transfer over a network where a low\-level driver collects multiple data packets that come from the hardware and sends an acknowledgement for each of them while waiting for a datagram or file transfer to complete\. It notifies its client only once when all the data has been collected and its integrity confirmed\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layers-batching.png" alt="Layers-batching" width=100% align="middle"/>

_Batching_: an upper layer forms a queue of commands and sends it as a single job to the layer below it\. This takes place in drivers for complex low\-level hardware, like printers, or in database access as _stored procedures_\. \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] describes the approach as _Combined Method_, _Enumeration Method_ and _Batch Method_ patterns\. Programming languages and frameworks may implement _foreach_ and _map/reduce_ which allow for a single command to operate on multiple pieces of data\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Layers-injection.png" alt="Layers-injection" width=100% align="middle"/>

_Strategy injection_: an upper layer installs an event handler \(hook\) into the lower layer\. The goal is for the hook to do basic pre\-processing, filtering, aggregation, and decision making to process the majority of events autonomously while escalating to the upper layer in exceptional or important cases\. That may help in such time\-critical domains as high\-frequency trading\.

Layers can be scaled independently, as [exemplified](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution) by common web applications that comprise a highly scalable and resource\-consuming frontend, somewhat scalable backend and unscalable data layer\. Another example is an OS \(lower layer\) that runs multiple user applications \(upper layer\)\.

</details>
<details>
<summary>#### Dependencies</summary>

Usually an upper layer depends on the _API_ \(application programming interface\) of the layer directly below it\. That makes sense as the lower the layer is, the more stable it tends to be: a user\-facing software gets updated on a daily or weekly basis while hardware drivers may not change for years\. As every update of a component may destabilize other components that depend on it, it is much more preferable for a quickly evolving component to depend on others instead of the other way round\.

Some domains, including embedded systems and telecom, require their lower layers to be polymorphic as they deal with varied hardware or communication protocols\. In that case an upper layer \(e\.g\. OS kernel\) defines a _service provider interface_ \(_SPI_\) which is implemented by every variant of the lower layer \(e\.g\. a device driver\)\. That allows for a single implementation of the upper layer to be interoperable with any subclass of the lower layer\. Such an approach enables [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins), [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel), and [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\. 

There may also be an [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) layer between your system’s SPI and an external API\. It is called _Anticorruption Layer_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], [_Database Abstraction Layer_](https://en.wikipedia.org/wiki/Database_abstraction_layer) / _Database Access Layer_ \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] / _Data Mapper_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\], _OS Abstraction Layer_ or _Platform Abstraction Layer / Hardware Abstraction Layer_, depending on what kind of component it adapts\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Layers-1.png" alt="Layers-1" width=89% align="middle"/>

A layer can be _closed_ \(_strict_\) or _open_ \(_relaxed_\)\. A layer above a closed layer depends only on the closed layer right below it – it does not see through it\. Conversely, a layer above an open layer depends on both the open layer and the layer below it\. The open layer is transparent\. That helps keep a layer which encapsulates one or two subdomains small: if such a layer were closed, it would have to copy much of the interface of the layer below it just to pass the incoming requests which it does not handle through to the layer below\. The optimization of the open layer has a cost: the team that works on the layer above an open layer needs to learn two APIs which may have incompatible terminology\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Layers-2.png" alt="Layers-2" width=93% align="middle"/>

If you ever need to _scale_ \(run multiple instances of\) a layer, you may notice that a layer which sends requests naturally supports multiple instances, with the instance address being appended to each request so that its destination layer knows where to send the response\. On the other hand, if there are multiple instances of a layer you call into, you need a kind of [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) to dispatch requests among the instances\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Layers-3.png" alt="Layers-3" width=93% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Layers_ are <ins>good</ins> for:

- _Small and medium\-sized projects\._ Separating the business logic from the low\-level code should be enough to work comfortably on codebases below 100 000 lines in size\.
- _Specialized teams_\. You can have a team per layer: some people, who are proficient in optimization, work on the highly loaded infrastructure, while others talk to the customers and write the business logic\.
- _Deployment to a specific hardware\._ Frontend instances run on client devices, a backend needs much RAM, the data layer demands a large HDD and security\. There is no way to unite them into a single generic component\.
- _Flexible scaling\._ It is common to have hundreds or thousands of frontend instances being served by several backend processes that use a single database\.
- _Real\-time systems_\. Hardware components and network events often need the software to respond within a set time limit\. This is achievable by separating the time\-critical code from normal priority calculations\. See [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) and [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) for improved solutions\.


_Layers_ are <ins>bad</ins> for:

- _Large projects\._ You are still going to enter _monolithic hell_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] if you reach 1 000 000 lines of code\.
- _Low\-latency decision making_\. If your business logic needs to be applied in real time, you cannot tolerate the extra latency caused by the interlayer communication\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Layers.png" alt="Layers" width=100% align="middle"/>

_Layers_:

- Can be applied to the internals of any module, for example, layering [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) results in [_Layered Services_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)\.
- Can be altered by [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) or extended with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), and/or [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) to form an extra layer\.
- Can be implemented by [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) yielding layers of services present in [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff), or [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\.
- May be closely related to [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) or the derived [_Separated Presentation_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#examples--separated-presentation)\.
- A layer often serves as a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), and/or [_\(Shared\) Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.


</details>
### Variants by isolation

There are [several grades](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#forces-asynchronicity-and-distribution) of layer isolation between unstructured [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) and distributed _Tiers_\. All of them are widely used in practice: each step adds its specific benefits and drawbacks to those of the previous stages until at some point it makes more sense to reject the next deal because its cons are too inconvenient for you\.

<details>
<summary>#### Synchronous layers, Layered Monolith</summary>

First you separate the high\-level logic from low\-level implementation details\. Then draw interfaces between them\. The layers will still call each other directly, but at least the code has been sorted out into some kind of structure, and you can now employ two or three dedicated teams, one per layer\. The cost is quite low – it is that the newly created interfaces will stand in the way of aggressive performance optimization\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| <span style="color:green">Structured code</span> | <span style="color:red">Lost opportunities for optimization</span> |
| <span style="color:green">Two or three teams</span> |  |


</details>
<details>
<summary>#### Asynchronous layers</summary>

For the next step you may decide to take will be to isolate the layers’ execution threads and data\. The layers will communicate only through in\-process messages, which are slower than direct calls and harder to debug, but now each layer can run at its own pace – a must for interactive systems\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Structured code | <span style="color:red">No</span> opportunities for optimization |
| Two or three teams | <span style="color:red">Some troubles with debugging</span> |
| <span style="color:green">The layers may differ in latency</span> |  |


</details>
<details>
<summary>#### A process per layer</summary>

Next, you may run each layer in a separate process\. You have to devise an efficient means of communication between them, but now the layers may differ in technologies, security, frequency of deployment, and even stability – the crash of one layer does not impact any of the others\. Moreover, you may scale each layer to make good use of the available CPU cores\. However, you will pay through even harder debugging, lower performance, and you will have to take care of error recovery, because if one of the components crashes, the others are likely to remain in an inconsistent state\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Structured code | No opportunities for optimization |
| Two or three teams | <span style="color:red">Troublesome</span> debugging |
| The layers may differ in latency | <span style="color:red">Some performance penalty</span> |
| <span style="color:green">The layers may differ in technologies</span> | <span style="color:red">Error recovery must be addressed</span> |
| <span style="color:green">The layers are deployed independently</span> |  |
| <span style="color:green">Software security isolation</span> |  |
| <span style="color:green">Software fault isolation</span> |  |
| <span style="color:green">Limited scalability</span> |  |


</details>
<details>
<summary>#### Distributed tiers</summary>

Finally, you may separate the hardware which the processes run on – going all out for distribution\. This allows you to fine\-tune the system configuration, run parts of the system close to its clients, and physically isolate the most secure components, with your scalability limited only by your budget\. The price is paid in latency and debugging experience\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Structured code | No opportunities for optimization |
| Two or three teams | <span style="color:red">Even worse</span> debugging |
| The layers may differ in latency | <span style="color:red">Definite</span> performance penalty |
| The layers may differ in technologies | Error recovery must be addressed |
| The layers are deployed independently |  |
| <span style="color:green">Full</span> security isolation |  |
| <span style="color:green">Full</span> fault isolation |  |
| <span style="color:green">Full</span> scalability |  |
| <span style="color:green">Layers vary in hardware setup</span> |  |
| <span style="color:green">Deployment close to clients</span> |  |


</details>
### Examples

The notion of layering seems to be so natural to our minds that most known architectures are layered\. Not surprisingly, there are several approaches to assigning functionality to and naming the layers:

<details>
<summary>#### Domain\-Driven Design \(DDD\) Layers</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/DDD.png" alt="DDD" width=86% align="middle"/>

\[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] recognizes four layers with the upper layers closer to the user:

- _Presentation_ \(_User Interface_\) – the user\-facing component \(frontend, UI\)\. It should be highly responsive to the user's input\. See [_Separated Presentation_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#examples--separated-presentation)\.
- _Application_ \(_Integration_, _Service_\) – the high\-level scenarios which build upon the API of the _domain_ layer\. It should be easy to change and to deploy\. See [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.
- _Domain_ \(_Model_, _Business Rules_\) – the bulk of the mid\- and low\-level business logic\. It should usually be well\-tested and performant\.
- _Infrastructure_ \(_Utility_, _Data Access_\) – the utility components devoid of business logic\. Their stability and performance is business\-critical but updates to their code are rare\.


For example, an online banking system comprises:

- the presentation layer which is its frontend; 
- the application layer which implements sequences of steps for payment, card to card transfer, and viewing a client’s history of transactions;
- the domain layer contains classes for various kinds of cards and accounts;
- the infrastructure layer with a database and libraries for encryption and interbank communication\.


However in practice you are much more likely to encounter the derived [_DDD\-style Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#dddstyle-hexagonal-architecture-onion-architecture-clean-architecture) than the original _DDD Layers_\.

We will often use the DDD naming convention while describing more complex architectures, some of which have all the four layers, while others merge several layers together or omit the frontend and concentrate on the components that contain the business logic\. 

</details>
<details>
<summary>#### Three\-Tier Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Three-Tier.png" alt="Three-Tier" width=98% align="middle"/>

Here the focus lies with the distribution of the components over heterogeneous hardware \(_Tiers_\):

- _Presentation_ \(_Frontend_\) tier – a user\-facing application which runs on a user’s hardware\. It is very scalable and responsive, but insecure\.
- _Logic_ \(_Backend_\) tier – the business logic which is deployed on the service provider’s side\. Its scalability is limited mostly by the funding committed, security is good but latency is high\.
- _Data_ \(_Database_\) tier – a service provider’s database which runs on a dedicated server\. It is not scalable but is very secure\.


In this case the division into layers resolves the conflict between scalability, latency, security, and cost as discussed in detail in the [chapter on distribution](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution)\.

> _Tiers_ don’t map to _Layers_ directly\. For example, a protocol support library which is used for communication between services belongs to the lowest \(infrastructure\) layer but to the middle \(backend\) tier\. The discrepancy is rooted in different natures \([views of the _4\+1 model_](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model)\) of the patterns in question: _Layers_ show the logical composition of the system while _Tiers_ deal with its physical structure \(deployment\)\.

</details>
<details>
<summary>#### Embedded systems</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Embedded.png" alt="Embedded" width=100% align="middle"/>

Bare metal and micro\-OS systems which run on low\-end chips use a different terminology, which is not unified across domains\. A generic example involves:

- _Presentation_ – a UI engine used by the _HMI_\. It may be a third\-party library or come as a part of the _SDK_\.
- _Human\-Machine Interface_ \(_HMI_ aka _MMI_\) – the UI and high\-level business logic for user scenarios, written by a [value\-added reseller](https://en.wikipedia.org/wiki/Value-added_reseller)\.
- _Software Development Kit_ \(_SDK_\) – the mid\-level business logic and device drivers, written by the [original equipment manufacturer](https://en.wikipedia.org/wiki/Original_equipment_manufacturer)\.
- [_Hardware Abstraction Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(_HAL_\) – the low\-level code that abstracts hardware registers to enable code reuse between hardware platforms\.
- _Firmware of Hardware Components_ – usually closed\-source binary pre\-programmed into chips by chipmakers\.
- _Hardware_ itself\.


It is of note that in this approach the layers form strongly coupled pairs\. Each pair is implemented by a separate party of the supply chain, which is an extra force that shapes the system into layers\.

An example of such a system can be found in an old mobile phone or a digital camera\.

</details>
### Evolutions

Layers are not without drawbacks which may force your system to evolve\. A summary of such evolutions is given below while more details can be found in [Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions)\.

<details>
<summary>#### Evolutions that make more layers</summary>

Not all the layered architectures are equally layered\. A [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) or database has already stepped into the realm of _Layers_ but is far from reaping all its benefits\. Such a system may continue its course in a few ways that were previously [discussed for _Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#evolutions-to-layers):

- Employing a _database_ \(if you don’t use one\) lets you rely on a thoroughly optimized state\-of\-the\-art subsystem for data processing and storage\.
- [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) are similarly reusable generic modules to be added at will\.
- Implementing an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) on top of your system may improve programming experience and runtime performance for your clients\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers to Layers.png" alt="Layers to Layers" width=100% align="middle"/>

It is also common to:

- Have the business logic divided into two layers\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers Split in Two.png" alt="Layers Split in Two" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions that help large projects</summary>

The main drawback \(and benefit as well\) of _Layers_ is that much or all of the business logic is kept together in one or two components\. That allows for easy debugging and fast development in the initial stages of the project but slows down and complicates work as the project grows in size \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. The only way for a growing project to survive and continue evolving at a reasonable speed is to divide its business logic into several smaller, [thus less complex](../Part_1_Foundations/Modules_and_complexity.md#modules-and-complexity), components that match subdomains \(_bounded contexts_ \[[DDD](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.zhw27orifw3i)\]\)\. There are several options for such a change, with their applicability depending on the domain:

- The middle layer with the main business logic can be divided into [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) leaving the upper [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) and lower [_database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) layers intact for future evolutions\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers Split Domain to Services.png" alt="Layers Split Domain to Services" width=100% align="middle"/>

- Sometimes the business logic can be represented as a set of directed graphs which is known as [_Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers Split to Event-Driven Architecture.png" alt="Layers Split to Event-Driven Architecture" width=100% align="middle"/>

- If you are lucky, your domain makes a [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers to Hierarchy.png" alt="Layers to Hierarchy" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions that improve performance</summary>

There are several ways to improve the performance of a layered system\. One we have [already discussed for _Shards_](../Part_2_Basic_Metapatterns/Shards.md#evolutions-that-share-data):

- [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) co\-locates the database and business logic and scales both dynamically\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers to Space-Based Architecture.png" alt="Layers to Space-Based Architecture" width=100% align="middle"/>

Others are new:

- Merging several layers improves latency by eliminating the communication overhead\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers Merge.png" alt="Layers Merge" width=100% align="middle"/>

- [Scaling](../Part_2_Basic_Metapatterns/Shards.md#shards) some of the layers may improve throughput\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_ Shard.png" alt="Layers: Shard" width=100% align="middle"/>

- [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) is the name for using multiple specialized databases\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers to Polyglot Persistence.png" alt="Layers to Polyglot Persistence" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions to gain flexibility</summary>

The last group of evolutions to consider is about making the system more adaptable\. We have already discussed the following [evolutions for _Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#evolutions-with-plugins):

- The behavior of the system may be modified with [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\.
- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) allows for abstracting the business logic from the technologies used in the project\.
- [_Scripts_](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) allow for customization of the system’s logic on a per client basis\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Layers - Further 2.png" alt="Monolith to Layers - Further 2" width=100% align="middle"/>

There is one new evolution which modifies the upper \(_orchestration_\) layer:

- The [orchestration layer](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) may be split into [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) to match the individual needs of several kinds of clients\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers to Backends for Frontends.png" alt="Layers to Backends for Frontends" width=100% align="middle"/>

</details>
### Summary

_Layered architecture_ separates the high\-level logic from the low\-level details\. It is superior for medium\-sized projects as it supports rapid development by two or three teams, is flexible enough to resolve conflicting forces, and provides many options for further evolution, which will come in handy when the project grows in size and complexity\.

