## Comparison of architectural patterns

This chapter is a compilation of small sections each of which examines one aspect of the architectural patterns included in this book\. It shows the value of having a list of metapatterns to iterate over and analyze\.

### Sharing functionality or data among services

Architectural patterns manifest several ways of sharing functionality or data among their components\. Let’s consider a basic example: calls to two pieces of business logic need to be logged, while the logger is doing something more complex than mere console prints\. The business logic also needs to access a system\-wide counter\.

<details>
<summary>#### Direct call</summary>

The simplest way to use a shared functionality \(aspect\) is to call the module which implements it directly\. This is possible if the users and the provider of the aspect reside in the same process, as in a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or module\-based \(single application\) [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.

Sharing data inside a process is similar, but usually requires some kind of protection, like an [RW lock](https://en.wikipedia.org/wiki/Readers–writer_lock), around it to serialize access from multiple threads\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png" alt="Sharing-DirectCall" width=100% align="middle"/>

</details>
<details>
<summary>#### Make a dedicated service</summary>

In a distributed system you can place the functionality or data to share into a separate service to be accessed over the network, yielding [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) for shared utilities or a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) / [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) for shared data\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png" alt="Sharing-DedicatedService" width=100% align="middle"/>

</details>
<details>
<summary>#### Delegate the aspect</summary>

A less obvious solution is [delegating](https://datatracker.ietf.org/doc/html/rfc1925) our needs to another layer of the system\. To continue our example of logging, a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) may log user requests and a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) – interservice communication\. In many cases one of these generic components is configurable to record all calls to the methods which we need to log – with no changes to the code\!

In a similar way a service may [behave as a function](../Part_1_Foundations/Arranging_communication.md#functional-decentralized-streaming-paradigm--choreography): receive all the data it needs in an input message and send back all its work as an output – and let the database access remain the responsibility of its caller\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png" alt="Sharing-Delegate" width=100% align="middle"/>

</details>
<details>
<summary>#### Replicate it</summary>

Finally, each user of a component can get its own replica\. This is done implicitly in [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) and explicitly in a [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) of [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) for libraries or [_Data Grid_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) of [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) for data\.

Another case of replication is importing the same code in multiple services, which happens in [single\-layer _Nanoservices_](../Part_2_Basic_Metapatterns/Services.md#inexact-nanoservices-api-layer)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png" alt="Sharing-Duplicate" width=100% align="middle"/>

</details>
<details>
<summary>#### Summary</summary>

There are four basic ways to share functionality or data in a system:

- Deploy everything together – messy but fast and simple\.
- Place the component in question into a shared service to be accessed over the network – slow and less reliable\.
- Let another layer of the system both implement and use the needed function on your behalf – easy but generic, thus it may not always fit your code’s needs\.
- Make a copy of the component for each of its users – fast, reliable, but the copies are hard to keep in sync\.


</details>
### Pipelines in architectural patterns

Several architectural patterns involve a unidirectional data flow – a [_pipeline_](https://en.wikipedia.org/wiki/Pipeline_(software))\. Strictly speaking, every data packet in a pipeline should:

- Move through the system over the same _route_ with no loops\.
- Be of the same _type_, making a _data stream_\.
- Retain its _identity_ on the way\.
- Retain _temporal order_ – the sequence of packets remains the same over the entire pipeline\.


Staying true to all of these points makes _Pipes and Filters_ – one of the oldest known architectures\. Yet there are other architectures that discard one or more of the conditions:

<details>
<summary>#### Pipes and Filters</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png" alt="Pipelineliness-PipesAndFilters" width=100% align="middle"/>

[_Pipes and Filters_](../Part_2_Basic_Metapatterns/Pipeline.md#pipes-and-filters-workflow-system) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] is about stepwise [processing of a data stream](../Part_1_Foundations/Four_kinds_of_software.md#streaming-continuous-raw-data-input)\. Each piece of data \(a video frame, a line of text or a database record\) passes through the entire system\.

This architecture is easy to build and has a wide range of applications, from hardware to data analytics\. Though each pipeline is specialized for a single use case, a new one can often be built of the same set of generic components – this skill is mastered by Linux admins through their use of shell scripts\.

</details>
<details>
<summary>#### Choreographed Event\-Driven Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png" alt="Pipelineliness-EventDrivenArchitecture" width=100% align="middle"/>

Relaxing the _type_ and loosening the _identity_ clauses opens the way to [_Choreographed Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], in which a service publishes notifications about anything it does that may be of interest to other services\. In such a system:

- There are multiple types of events going in different directions, like if several branched pipelines were built over the same set of services\.
- A service may aggregate multiple incoming events to publish a single, seemingly unrelated, event later when some condition is met\. For example, a warehouse delivery collects individual orders till it gets a truckload of them or until the evening comes and no new orders are accepted\.


This architecture covers way more complex use cases than [_Pipes and Filters_](../Part_2_Basic_Metapatterns/Pipeline.md#pipes-and-filters-workflow-system) as multiple pipelines are present in the system and because processing an event is allowed to have loosely related consequences \(as with the parcel and truck\)\.

</details>
<details>
<summary>#### Command Query Responsibility Segregation \(CQRS\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png" alt="Pipelineliness-CQRS" width=100% align="middle"/>

When data from events is stored for a future use \(as with the aggregation above\), the _type_ and _temporal order_ are ignored but data _identity_ may be retained\. A [_CQRS_\-based system](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] separates paths for write \(_command_\) and read \(_query_\) requests, making a kind of data processing pipeline with the database in the middle, which stores events for an indeterminate amount of time\. It is the database that reshuffles the order of events, as a record it stores may be queried at any time, maybe in a year from its addition – or never at all\.

</details>
<details>
<summary>#### Model\-View\-Controller \(MVC\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png" alt="Pipelineliness-MVC" width=100% align="middle"/>

[_Model\-View\-Controller_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] completely neglects the _type_ and _identity_ limitations\. It is a coarse\-grained pattern where the input source produces many kinds of events that go to the main module which does something and outputs another stream of events of no obvious relation to the input\. A mouse click does not necessarily result in a screen redraw, while a redraw may happen on timer with no user actions\. In fact, the pattern conjoins two different short pipelines\.

</details>
<details>
<summary>#### Summary</summary>

There are four architectures with unidirectional data flow, which is characteristic of [_pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline):

- [_Pipes and Filters_](../Part_2_Basic_Metapatterns/Pipeline.md#pipes-and-filters-workflow-system),
- [_Choreographed Event\-Driven Architecture_ \(_EDA_\)](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration),
- [_Command \(and\) Query Responsibility Segregation_ \(_CQRS_\)](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs),
- [_Model\-View\-Controller_ \(_MVC_\)](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine)\.


The first two, being true pipelines, are built around data processing and transformation, while for the others it is just an aspect of implementation – their separation of input and output yields pairs of streams\.

</details>
### Dependency inversion in architectural patterns

I am no fan of [_SOLID_](https://en.wikipedia.org/wiki/SOLID) – to the extent of being unable to remember what those five letters mean – thus I was really surprised to notice that one of its principles, namely [_dependency inversion_](https://en.wikipedia.org/wiki/Dependency_inversion_principle), is quite common with architectural patterns, which means that it is way more generic than _OOP_ it is promoted for\.

Let’s see how dependency inversion is used on system level\.

<details>
<summary>#### Patterns that build around it</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/DI-1.png" alt="DI-1" width=100% align="middle"/>

Both [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) and the derived [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) rely on dependency inversion for the same reason – to protect the _core_, which contains the bulk of the code, from variability in the external components it uses\. The _core_ operates interfaces \([_SPI_](https://en.wikipedia.org/wiki/Service_provider_interface)s\) which it defines so that it may not care whatever is behind an interface\.

It is the nature of the polymorphic components that distinguishes the patterns:

- [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) allow for small pieces of code, typically contributed by outside developers, to provide customizable parts of the system’s algorithms and decision making\. Oftentimes the core team has no idea of how many diverse plugins will be written for their product\.
- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) is about breaking dependency of the core on external libraries or services by employing [_adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\. Each adapter depends both on the core’s SPI and on the API of the component which it adapts\. As interfaces and contracts vary among vendors and even versions of software, which we want to be interchangeable, we need adapters to wrap the external components to make them look identical to our core\. Besides, [_stub_ or _mock_](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) adapters help develop and test the core in isolation\.


</details>
<details>
<summary>#### Patterns that often rely on it</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/DI-2.png" alt="DI-2" width=100% align="middle"/>

A few more metapatterns tend to use this approach to earn its benefits, even though dependency inversion is not among their integral features:

- [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel), yet another metapattern derived from [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins), distributes resources of _providers_ among _consumers_\. Polymorphism is crucial for some of its variants, including [_Operating System_](../Part_5_Implementation_Metapatterns/Microkernel.md#operating-system), but may rarely benefit others, such as [_Software Framework_](../Part_5_Implementation_Metapatterns/Microkernel.md#software-framework)\.
- [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc) distributes responsibility over a tree of components\. If the nodes of the tree are polymorphic, they are easier to operate, and there is dependency inversion\. However, in practice, a parent node may often be strongly coupled to the types of its children and access them directly\.
- In another kind of [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy), namely [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) \(aka _Services of Services_\), each [_Cell_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) [may employ](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) a [_Cell Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) and outbound [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) to isolate its business logic from the environment – just like [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) does for its monolithic core\.


</details>
<details>
<summary>#### Patterns that may use it</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/DI-3.png" alt="DI-3" width=100% align="middle"/>

Finally, two basic architectures, [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), may resort to something similar to dependency inversion to decouple their constituents:

- We often see a higher layer to depend on and a lower layer to implement a standardized interface, like POSIX or SQL, to achieve _interoperability_ with other implementations \(which is yet another wording for polymorphism\)\.
- A service may follow the concept of [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) by using an [_Anti\-Corruption Layer_](../Part_2_Basic_Metapatterns/Services.md#dependencies) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] or [_CQRS Views_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] as [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) that protect it from changes in other system components\.


</details>
<details>
<summary>#### Summary</summary>

Many architectural patterns employ dependency inversion by adding:

- an _interface_ to enable polymorphism of their lower\-level components or 
- [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) to protect a component from changes in its dependencies\.


The two approaches apply in different circumstances:

- If you can enforce your rules of the game on the suppliers of the external components, you merely _define an SPI_, and expect the suppliers to implement and obey it\.
- If the suppliers are independent and it is your side that adapts to their rules, you should _add Adapters_ to translate between your lovely SPI and their whimsical APIs\.


</details>
### Indirection in commands and queries

_We can solve any problem by introducing an extra level of indirection_ – states the [old adage](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)\. We will not explain how this rule drives [deep learning](https://en.wikipedia.org/wiki/Deep_learning), at least for now\. Instead, let’s concentrate our effort on indirection in communication between services\.

Each component operates its own _domain model_ \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] which translates into objects and/or procedures convenient for use in the component’s subdomain\. However, should a system cover multiple subdomains, the best models for its parts to operate start to mismatch\. Furthermore, they are likely to diverge progressively over time as requirements heap up and [the project matures](../Part_6_Analytics/Architecture_and_product_life_cycle.md#architecture-and-product-life-cycle)\.

If we want for each module or service to continue with a model that fits its needs, we have to protect it from the influence of models of other components by employing indirection – a translator – between them\.

> In a system of subdomain\-dedicated [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) a service may need to operate entities that are defined in another service’s subdomain\. For example, the financial and recruiting departments’ software operates employees, but the employee data which each department needs is different\. Moreover, it also differs from the employee records in the HR department which is responsible for adding, editing, and discarding the employees\. We don’t want our accountants to spend their nights seeking the correlation between salaries, birthday horoscopes from HRs, and MBTI tests from the recruiters\.

<details>
<summary>#### Command \(OLTP\) systems</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Indirection-Command.png" alt="Indirection-Command" width=100% align="middle"/>

More often than not our system consists of services that command each other: via [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)s, requests or even notifications – no matter how, one component makes a call to action which other\(s\) should obey\.

In such a case we employ an [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) between two services or an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) when cooperation of several services is needed to execute our command:

- An [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] is an _Adapter_ on the dependent service’s side: as soon as we call another service, we start depending on its interface, while it is in our interest to isolate ourselves from its peculiarities and possible future changes\. Thus we should better write and maintain a component to translate the foreign interface, defined in terms of the foreign domain model, into terms convenient for use with our code\. Even if we subscribe to notifications, we may also want to have an _Adapter_ to transform their payload\.
- An [_Open Host Service_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] resides on the other side of the connection – it is an _Adapter_ that a service provider installs to hide the implementation details of its service from its users\. It will typically translate from the provider’s domain model into a more generic \(subdomain\-agnostic\) interface suitable for use by services that implement other subdomains\.
- An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(which can be an [_API Composer_](../Part_3_Extension_Metapatterns/Orchestrator.md#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], [_Process Manager_](../Part_3_Extension_Metapatterns/Orchestrator.md#process-manager-orchestrator) \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\], or [_Saga Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\) spreads a command to multiple services, waits for each of them to execute their part, and cleans up after possible failures\. It tends to be more complex than other translators because of the coordination logic involved\.


</details>
<details>
<summary>#### Query \(OLAP\) systems</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Indirection-Query.png" alt="Indirection-Query" width=100% align="middle"/>

There is often another aspect of communication in a system, namely, information collection and analysis\. And it runs into a different set of issues which cannot be helped by mere interface translation\.

Each service operates and stores data in its own format and schema which matches its _domain model_, as discussed above\. When another service needs to analyze the foreign data according to its own domain model, it encounters the fact that the foreign format\(s\) and schema\(s\) don’t allow for efficient processing – in the worst case it would have to read and re\-process the entire foreign service’s dataset to execute a query\.

The solution employs an intermediate database as a translator from the provider’s to consumer’s preferred data access mode, format, and schema:

- A [_CQRS View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] resides in the data consumer and aggregates the stream of changes published by the data provider\. This way the consumer can know whatever it needs about the state of the provider without making an interservice call\.
- [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh) \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] is about each service exposing a general\-use public interface for streaming and/or querying its data\. Maintaining one often requires the service to set up an internal [_Reporting Database_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh)\.
- A [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] aggregates streams from multiple services to collect their data together, making it available for efficient queries \(joins\)\.


</details>
<details>
<summary>#### Summary</summary>

We see that though command\-dominated \(_operational_ or _transactional_\) and query\-dominated \(_analytical_\) systems differ in their problems, the architectural solutions which they employ to decouple their component services match perfectly:

- [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) or [_CQRS View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) is used on the consumer’s side,
- [_Open Host Service_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) or [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh)’s [_Reporting Database_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) is on the provider’s side,
- [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) or [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) coordinates multiple providers\.


Which shows that the principles of software architecture are deeper than the [CQRS](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation) dichotomy\.

</details>
