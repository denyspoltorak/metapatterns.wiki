## Ambiguous patterns

We’ve seen a single pattern come under many names, as happens with [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), and also one name used for multiple topologies, as with [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), which may [orchestrate each other](../Part_1_Foundations/Arranging_communication.md#mutual-orchestration), make a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), or be components of the [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) \(_SOA_\)\. On top of that, there are several pattern names that are often believed to be unambiguous while each of them sees conflicting definitions in books or over the web \(thanks to [_Semantic Diffusion_](https://martinfowler.com/bliki/SemanticDiffusion.html) or independent coining of the term by multiple authors\)\. Let’s explore the last kind, which is the most dangerous both for your understanding of other people and for your time wasted in arguments\.

<details>
<summary>#### Monolith</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Monolith.png" alt="Ambiguous-Monolith" width=100% align="middle"/>

The old books, namely \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] and \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\], described a _tightly coupled [unstructured_ system](../Part_2_Basic_Metapatterns/Monolith.md#monolith), where anything depends on everything, as _monolithic_, which matched the meaning of the word in Latin – “single stone”\.

Then something evil happened – I believe that the proponents of [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), backed by the hype and money they had earned from corporations, started labeling any _non\-distributed_ system as _monolithic_, obviously to contrast the negative connotation of the word to their own most progressive design\.

It took only a decade for the karma to strike back – when the new generation behind [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) redefined _monolithic_ as a _single unit of deployment_ – to call the now obsolescent _SOA_ systems [_Distributed Monoliths_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#distributed-monolith) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] because their services used to grow so coupled that they had to be deployed together\.

The novel misnomers, [_Layered Monolith_](../Part_2_Basic_Metapatterns/Layers.md#synchronous-layers-layered-monolith) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] and [_Modular Monolith_](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], which denote an application partitioned by abstractness or subdomain, correspondingly, add to the confusion\.

</details>
<details>
<summary>#### Reactor</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Subtypes of Monolith.png" alt="Subtypes of Monolith" width=100% align="middle"/>

People [tend to call](http://ithare.com/category/reactors/) any event\-driven service a _Reactor_\. In fact, there are three patterns that describe threading models for an event\-handling system:

- A [_Reactor_](../Part_2_Basic_Metapatterns/Monolith.md#multithreaded-reactor-a-thread-per-task) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] runs each task in a dedicated thread and blocks it on any calls outside of the component\. That allows for normal _imperative programming_ but is resource\-consuming and not very responsive or flexible\.
- A [_Proactor_](../Part_2_Basic_Metapatterns/Monolith.md#proactor-one-thread-many-tasks) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] relies on a single thread to serve all the system’s tasks in an interleaved manner, just like an OS uses a CPU core to run multiple processes\. The resulting non\-blocking code is fragmented \(thus known as _callback hell_\) but it can address any incoming event immediately\. This suits [real\-time control systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.
- [_Half\-Sync/Half\-Async_](../Part_2_Basic_Metapatterns/Monolith.md#inexact-halfsynchalfasync-coroutines-or-fibers) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] is what we know better as _coroutines_ or _fibers_ – there are multiple _Reactor_\-like lightweight threads that block on a _Proactor_\-like engine which translates between synchronous calls from the user code and asynchronous system events\.


In most cases we’ll hear of _Proactor_ being called _Reactor_ – probably because _Reactor_ was historically the first and the simplest of the three patterns, and it is similar in name to _reactive programming_ found in _Proactor_\.

</details>
<details>
<summary>#### Microkernel</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Microkernel.png" alt="Ambiguous-Microkernel" width=80% align="middle"/>

_Microkernel_ is another notable case\. The confusion over it goes all the way back to \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] which used [operating systems](../Part_5_Implementation_Metapatterns/Microkernel.md#operating-system) as examples of [_Plugin Architecture_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\. I believe that it was a mismatch:

- An operating system is mainly about sharing the resources of producers among consumers, where both the producers and consumers may be written by external teams\. The _kernel_ itself does not feature much logic – its role is to connect the other components together\.
- _Plugins_, on the other hand, extend or modify the business logic of the _core_ – which alone is the reason for the system to exist and is in no way “_micro\-_” as it got the bulk of the system’s code\. In many such systems _plugins_ are utterly optional – which cannot be said of _OS drivers_\.


Thus, here we have two architectural patterns of arguably similar structure \([_Microkernel/Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) of \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] omit 3 of 5 components of the original [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) of \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\]\) but very different intent and action known under the same name\.

</details>
<details>
<summary>#### Domain Services</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-DomainServices.png" alt="Ambiguous-DomainServices" width=74% align="middle"/>

I was told that [_Domain Services_](../Part_2_Basic_Metapatterns/Services.md#whole-subdomain-subdomain-services) of \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] are an incorrect term – because a _domain service_ is always limited to the [_domain_ layer](../Part_2_Basic_Metapatterns/Layers.md#domaindriven-design-ddd-layers) of \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] while those of \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] also cover the _application_ and, maybe, _infrastructure_\.

I believe that both definitions are technically correct, if the difference in the meaning of _domain_ is accounted for\. In \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] _domain_ is almost synonymous with a _bounded context_ of \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], while \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] more often uses that word for the name of its middle layer which contains _business rules_\.

</details>
<details>
<summary>#### Service\-Based Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-ServiceBasedArchitecture.png" alt="Ambiguous-ServiceBasedArchitecture" width=100% align="middle"/>

\[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] calls anything service\-based a _service\-based architecture_\.

\[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] differentiates [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) and [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), leaving whatever remains \(large [subdomain\-scale services](../Part_2_Basic_Metapatterns/Services.md#whole-subdomain-subdomain-services)\) under the name of [_Service\-Based Architecture_](../Part_2_Basic_Metapatterns/Services.md#servicebased-architecture)\.

Both definitions are technically correct\. One is wider than the other\.

</details>
<details>
<summary>#### Front Controller</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-FrontController.png" alt="Ambiguous-FrontController" width=70% align="middle"/>

\[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] defines [_Front Controller_](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648617(v=pandp.10)?redirectedfrom=MSDN) as an [_MVC_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) derivative for backend programming\. In this pattern multiple web pages share a request processing component which turns the incoming requests into commands and forwards them to appropriate page classes\.

The definition from \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] is much more interesting – it describes an [_Choreographed Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) with a [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) embedded in the first \(client\-facing\) service\. The [_Front Controller_](../Part_3_Extension_Metapatterns/Combined_Component.md#front-controller) subscribes to notifications from downstream services to know the status of every request it has passed to the [_pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.

</details>
<details>
<summary>#### Cells</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Cells.png" alt="Ambiguous-Cells" width=100% align="middle"/>

The fresh _Cell\-Based Architecture_ also has multiple definitions\. 

- WSO2 [wrote](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) about a [_Cell_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster) as a group of services which is encapsulated from the remaining system by a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(for incoming traffic\) and sometimes _Adapters_ \(for outgoing traffic\) and often uses a dedicated [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) – causing each _Cell_, though internally distributed, to be treated by other components as a single service\. This makes designing and managing a large system a bit simpler by introducing a [_hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\.
- Amazon [promotes](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) its [_Cells_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) as [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) of the whole system which run in multiple geographic regions\. That grants fault tolerance and improves performance as each client has an instance of the system deployed to a nearby datacenter, but it does not have much impact on organization and complexity of the code\.


This case looks like Amazon’s hijacking and redefining a popular emerging technology, though I may be wrong about that as I did not investigate the history of the term\. 

</details>
<details>
<summary>#### Nanoservices</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Nanoservices.png" alt="Ambiguous-Nanoservices" width=100% align="middle"/>

The _Nanoservices_ pattern is another emerging technology and it seems to have never been strictly defined\. Most sources agree that a [_nanoservice_](../Part_2_Basic_Metapatterns/Services.md#single-function-faas-nanoservices) is a cloud\-based function \([_FaaS_](https://en.wikipedia.org/wiki/Function_as_a_service)\), similar to a _service_ with a single API method but, just as with the old good [_services_](../Part_2_Basic_Metapatterns/Services.md#services), they differ in the ways they use the novel technology:

- Diego Zanon in _Building Serverless Web Applications_ proposes a [single layer of nanoservices](../Part_2_Basic_Metapatterns/Services.md#inexact-nanoservices-api-layer), each implementing a method of the system’s public API, to be used as a thin backend\.
- [Here](https://increment.com/software-architecture/the-rise-of-nanoservices/) we have nanoservices [built into](../Part_2_Basic_Metapatterns/Pipeline.md#function-as-a-service-faas-nanoservices-pipelined) a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), similar to [_Choreographed Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\. 
- [Another article](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) proposes to [\(re\)use them](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#nanoservices) in [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) style\.


Moreover, there are a couple of sources that call a nanoservice something totally different:

- [There is a concept](https://nanoservices.io/docs/docs/building/introduction/) of nanoservice as a module that can run both as a separate service and as a part of a binary – allowing for a team to choose if they want their system to run as a single process or become distributed\. _Nano\-_ is because an in\-process module is more lightweight than a [_microservice_](../Part_2_Basic_Metapatterns/Services.md#microservices)\. This idea resembles [_Modular Monolith_](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] and [_Actor Frameworks_](../Part_2_Basic_Metapatterns/Services.md#actors)\.
- And [here](https://dev.to/siy/nanoservices-or-alternative-to-monoliths-and-microservices-12bb) we have something akin to [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) but it is also called _Nanoservices_ – as the proposed framework makes new components so easy to create that programmers tend to write many smaller _nanoservices_ instead of a single [_microservice_](../Part_2_Basic_Metapatterns/Services.md#part-of-a-subdomain-microservices)\.


In my opinion, the disarray happened because the notion of _making smaller microservices_ got hyped but was never adopted widely enough to become an industry standard, therefore everybody follows their own vision about what _smaller_ means\.

</details>
<details>
<summary>#### Summary</summary>

A few names of architectural patterns cause confusion as the meaning of each of them changes from source to source\. This book aims at identifying such issues and building a cohesive understanding of software and system architecture, similar to the _ubiquitous language_ of \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.

</details>
