## Orchestrator

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

_One ring to rule them all\._ Make a service to integrate other services\.

<ins>Known as:</ins> Orchestrator \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], Orchestrated Services, Service Layer \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\], Application Layer \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], Wrapper Facade \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\], Multi\-Worker \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\], Controller / Control, Workflow Owner \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] of [Microservices](../Part_2_Basic_Metapatterns/Services.md#microservices), and Processing Grid \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] of [Space\-Based Architecture](../Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture)\.

<ins>Aspects:</ins>

- Mediator \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\],
- Facade \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\]\.


<ins>Variants:</ins> 

By transparency:

- Closed or strict,
- Open or relaxed\.


By structure \(not exclusive\):

- Monolithic,
- Sharded, 
- Layered \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- A service per client type \([_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\),
- A service per subdomain \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] \([_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\),
- A service per use case \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] \([_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\-style\)\.


By function:

- API Composer \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] / Remote Facade \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] / [Gateway Aggregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) / Composed Message Processor \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] / [Scatter\-Gather](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html) \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [MapReduce](https://en.wikipedia.org/wiki/MapReduce) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\],
- Process Manager \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] / Orchestrator \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], 
- \(Orchestrated\) Saga \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] / Saga Orchestrator \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] / [Saga Execution Component](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) / Transaction Script \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] / Coordinator \[[POSA3](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa2)\],
- [Integration \(Micro\-\)Service](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) / Application Service,
- \(with a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\) API Gateway \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] / Microgateway, 
- \(with a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\) Event Mediator \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], 
- \(with a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) and [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\) Enterprise Service Bus \(ESB\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Structure:</ins> A layer of high\-level business logic built on top of lower\-level services\.

<ins>Type:</ins> Extension\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Separates integration concerns from the services – decouples the services’ APIs | May increase latency for global use cases |
| Global use cases can be changed and deployed independently from the services | Qualities of the services become coupled to an extent |
| Decouples the services from the system’s clients | API design is an extra step before implementation |


<ins>References:</ins> \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] discusses orchestration in its chapters on _Event\-Driven Architecture_, _Service\-Oriented Architecture_, and _Microservices_\. \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] describes orchestration\-based _Sagas_ and its Order Service acts as an _Application Service_ without explicitly naming the pattern\. \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] defines several variants of _Facade_\.

An _Orchestrator_ takes care of global use cases \(those involving multiple services\) thus allowing each service to specialize in its own subdomain and, ideally, forget about the existence of all the other services\. This way the entire system’s high\-level logic \(which is subject to frequent changes\) is kept \(and deployed\) together, isolated from usually more complex subdomain\-specific services\. Dedicating a [layer](../Part_2_Basic_Metapatterns/Layers.md#layers) to global scenarios makes them relatively easy to implement and debug, while the corresponding development team that communicates with clients shelters other narrow\-focused teams from disruptions\. The cost of employing an _Orchestrator_ is both degraded performance when compared to basic [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) that rely on [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] and some coupling of the properties of the orchestrated services as the _Orchestrator_ usually treats every service in the same way\.

An _Orchestrator_ fulfills two closely related roles:

- As a _Mediator_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] it keeps the states of the underlying components \(services\) consistent by propagating changes that originate in one component to the rest of the system\. This role is prominent in [_control_ software](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input), pervading automotive, aerospace, and IoT industries\. The _Mediator_ role also emerges as [_Saga_](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\.
- As a _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] it builds high\-level scenarios out of smaller steps provided by the services or modules it controls\. This role is obvious for [_processing_ systems](../Part_1_Foundations/Four_kinds_of_software.md#computational-single-run-user-input) where clients communicate with the _Facade_, but it is also featured in _control_ software, because sometimes a simple event may trigger a complex multi\-component scenario managed by the system’s _Orchestrator_\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Misc/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

[Data _processing_](../Part_1_Foundations/Four_kinds_of_software.md#computational-single-run-user-input) systems, such as backends, may deploy multiple [instances](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of stateless _Orchestrators_ to improve stability and performance\. In contrast, an _Orchestrator_ in [_control_ software](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) incorporates the highest\-level view of the system’s state thus it cannot be easily replicated \(as any replicated state must be kept synchronized, introducing delay or inconsistency in decision\-making\)\.

<details>
<summary>#### Performance</summary>

When compared to [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography), [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) usually worsens latency as it involves extra steps of communication between the _Orchestrator_ and orchestrated components\. However, the effects should be estimated on case by case basis, as there are exceptions in at least the following cases:

- An _Orchestrator_ may cache the state of the orchestrated system, gaining the ability to immediately respond to read requests with no need to query the underlying components\. This is very common with [_control_ systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input)\.
- An _Orchestrator_ may persist a write request, respond to the client, and then start the actual processing\. Persistence grants that the request will eventually be completed as it can be restarted\.
- An _Orchestrator_ may run multiple subrequests in parallel, reducing latency compared to a chain of choreographed events\.
- In a highly loaded or latency\-critical system, orchestrated services may establish direct data streams that bypass the _Orchestrator_\. A classic example is [VoIP](https://en.wikipedia.org/wiki/Voice_over_IP) where the call establishment logic \(SIP\) goes through an orchestrating server while the voice or video \(RTP\) is streaming directly between the clients\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

I don’t see how orchestration can affect throughput as in most cases the _Orchestrator_ can be scaled\. However, scaling weakens consistency as then no instance of the _Orchestrator_ has exclusive control over the system’s state\.

</details>
<details>
<summary>#### Dependencies</summary>

An _Orchestrator_ may depend on the _APIs_ of the services it orchestrates or define _SPIs_ for them to implement, with the first mode being natural for its _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] aspect and the second one for the _Mediator_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\]:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

If an _Orchestrator_ is added to integrate existing components, it will use their APIs\.

In large projects, where each service gets a separate team, the APIs need to be negotiated beforehand, and will likely be owned by the orchestrated services\.

Smaller \(single\-team\) systems tend to be developed top\-down, with the _Orchestrator_ being the first component to implement, thus it defines the interfaces it uses\. 

Likewise, [control systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) tend to reverse the dependencies, with their services depending on the orchestrator’s SPI – either because their events originate with the services \(so the services must have an easy way to contact the _Orchestrator_\) or to provide for polymorphism between the low\-level components\. See the [chapter on _orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) for more details\.

</details>
<details>
<summary>#### Applicability</summary>

_Orchestrators_ <ins>shine</ins> with:

- _Large projects\._ The partition of business logic into a high\-level application \(_Orchestrator_\) and the multiple [subdomain _Services_](../Part_2_Basic_Metapatterns/Services.md#whole-subdomain-subdomain-services) it relies on provides perfect code decoupling and team specialization\.
- _Specialized teams\._ As an improvement over [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), the teams which develop deep knowledge of subdomains will delegate communication with customers to the application team\.
- _Complex and unstable requirements_\. The _integration_ layer \(_Orchestrator_\) should be high\-level and simple enough to be easily extended or modified to cover most of the customer requests or marketing experiments without much help from the domain teams\.


_Orchestrators_ <ins>fail</ins> in:

- _Huge projects\._ At least one aspect of complexity is going to hurt\. Either the number of the subdomain services and the size of their APIs will make it impossible for an _Orchestrator_ programmer to find the correct methods to call, or the _Orchestrator_ itself will become unmanageable due to the number and length of its use cases\. This can be addressed by dividing the _Orchestrator_ into a layer of services \(resulting in [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) or [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services)\) or multiple layers \(often yielding [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\)\. It is also possible to go for the [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) as that has more fine\-grained components\.
- _Small projects_\. The implementation overhead of defining and stabilizing service APIs and the performance penalty of the extra network hop may outweigh the extra flexibility of having the _Orchestrator_ as a separate system component\.
- _Low latency_\. Any system\-wide use case will make multiple calls between the application \(_Orchestrator_\) and services, with each interaction adding to the latency\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

_Orchestrator_:

- Extends [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) or, rarely, [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), or [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) \(forming _Layers_\)\.
- Can be merged with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) into an [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway), with a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) into an [_Event Mediator_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator), or with a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) and [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) into an [_Enterprise Service Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\.
- Is a special case \(single service\) of [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff), [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) or \(2\-layer\) [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\.
- Can be implemented by a [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\.


</details>
### Variants by transparency

It seems that an _Orchestrator_, just like a [_layer_](../Part_2_Basic_Metapatterns/Layers.md#layers), which it is, [can be](../Part_2_Basic_Metapatterns/Layers.md#dependencies) _open_ \(_relaxed_\) or _closed_ \(_strict_\):

<details>
<summary>#### Closed or strict</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Closed.png" alt="Orchestrator - Closed" width=90% align="middle"/>

A _strict_ or _closed Orchestrator_ isolates the orchestrated services from their users – all the requests go through the _Orchestrator_, and the services don’t need to intercommunicate\. 

</details>
<details>
<summary>#### Open or relaxed</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Open.png" alt="Orchestrator - Open" width=92% align="middle"/>

An _open Orchestrator_ implements a subset of system\-wide scenarios that require strict data consistency while less demanding requests go from the clients directly to the underlying services, which rely on [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography) or [_shared data_](../Part_1_Foundations/Arranging_communication.md#shared-data) for communication\. Such a system sacrifices the clarity of design to avoid some of the drawbacks of both _choreography_ and _orchestration_:

- The orchestrator development team, which may be overloaded or slow to respond, is not involved in implementing the majority of use cases\.
- Most of the use cases avoid the performance penalty caused by the orchestration\.
- Failure of the _Orchestrator_ does not disable the entire system\.
- The relaxed _Orchestrator_ still allows for synchronized changes of data in multiple services, which is rather hard to achieve with choreography\.


</details>
### Variants by structure \(can be combined\)

The orchestration \(application \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] / [integration](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) / [composite](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md)\) layer has several structural \(implementation\) options:

<details>
<summary>#### Monolithic</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Monolythic.png" alt="Orchestrator - Monolythic" width=42% align="middle"/>

A single _Orchestrator_ is deployed\. This option fits ordinary medium\-sized projects\.

</details>
<details>
<summary>#### Scaled</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Scaled.png" alt="Orchestrator - Scaled" width=100% align="middle"/>

High availability requires multiple [instances](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of a stateless _Orchestrator_ to be deployed\. A _Mediator_ \([_Saga_](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator), writing _Orchestrator_\) may store the current transaction’s state in a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) to assure that if it crashes there is always another instance ready to take up its job\.

High load systems also require multiple instances of _Orchestrators_ because a single instance is not enough to handle the incoming traffic\.

> Not all data is made equal\. For example, an online store has different requirements for reliability of its buyers’ cart contents and the payments\. If the current buyers’ carts become empty when the store’s server crashes, that makes only a minor annoyance\. However, any financial data loss or a corrupted money transfer is a real trouble\. Therefore an online store may implement its cart with a simple in\-memory _Orchestrator_, but should be very careful about the payments workflow, every step of which must be persisted to a reliable database\. 

</details>
<details>
<summary>#### Layered</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Layered.png" alt="Orchestrator - Layered" width=100% align="middle"/>

\[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] describes an option of a layered [_Event Mediator_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator)\. A client’s request comes to the topmost layer of the _Orchestrator_ which uses the simplest \(and least flexible\) framework\. If the request is found to be complex, it is forwarded to the second layer which is based on a more powerful technology\. And if it fails or requires a human decision then it is forwarded again to the even more complex custom\-tailored orchestration layer\.

That allows the developers to gain the benefits of a high\-level declarative language in a vast majority of scenarios while falling back to hand\-written code for a few complicated cases\. The choice is not free as programmers need to learn multiple technologies, interlayer debugging is anything but easy and performance is likely to be worse than that of a monolithic _Orchestrator_\.

A similar example is using an [_API Composer_](#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) for the top layer, followed by a [_Process Manager_](#process-manager-orchestrator) and a [_Saga Engine_](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\.

</details>
<details>
<summary>#### A service per client type \(Backends for Frontends\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - BFF.png" alt="Orchestrator - BFF" width=100% align="middle"/>

If your clients strongly differ in workflows \(e\.g\. [OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing) and [OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing), or user and admin interfaces\), implementing dedicated _Orchestrators_ is an option to consider\. That makes each client\-specific _Orchestrator_ smaller and more cohesive than the unified implementation would be and gives more independence to the teams responsible for different kinds of clients\.

This pattern is known as [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) and has a chapter of its own\.

</details>
<details>
<summary>#### A service per subdomain \(Hierarchy\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - Hierarchy.png" alt="Orchestrator - Hierarchy" width=100% align="middle"/>

In large systems a single _Orchestrator_ is very likely to become overgrown and turn into a development bottleneck \(see [_Enterprise Service Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\)\. Building a [_hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) of _Orchestrators_ may help \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], but only if the domain itself is hierarchical\. The top\-level component may even be a [_Reverse Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) if no use cases cross subdomain borders or if the sub\-orchestrators employ [choreography](../Part_1_Foundations/Arranging_communication.md#choreography), resulting in a flat [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services)\. Otherwise it is a tree\-like [_Orchestrator of Orchestrators_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.

</details>
<details>
<summary>#### A service per use case \(SOA\-style\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Orchestrator - SOA.png" alt="Orchestrator - SOA" width=100% align="middle"/>

\[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] advises for single\-purpose _Orchestrators_ in [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices): each _Orchestrator_ manages one use case\. This enables fine\-grained scalability but will quickly lead to integration hell as new scenarios keep getting added to the system\. Overall, such a use of _Orchestrators_ resembles the [_task layer_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa) of [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\.

</details>
### Variants by function

_Orchestrators_ may function in slightly different ways:

<details>
<summary>#### API Composer, Remote Facade, Gateway Aggregation, Composed Message Processor, Scatter\-Gather, MapReduce</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/API Composer.png" alt="API Composer" width=100% align="middle"/>

_API Composer_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a kind of _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] which decreases the system’s latency by translating a high\-level incoming message into a set of lower\-level internal messages, sending them to the corresponding [services](../Part_2_Basic_Metapatterns/Services.md#services) in parallel, waiting for results and collecting the latter into a response to the original message\. Such a logic may often be defined declaratively in a third\-party tool without writing any low\-level code\. _Remote Facade_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] is a similar pattern which makes synchronous calls to the underlying components – it exists to implement a coarse\-grained protocol with the system’s clients, so that a client may achieve whatever it needs through a single request\. [_Gateway Aggregation_](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) is a generalization of these patterns\.

_Composed Message Processor_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] disassembles _API Composer_ into smaller components: it uses a _Splitter_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] to subdivide the request into smaller parts, a _Router_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] to send each part to its recipient, and an _Aggregator_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] to collect the responses into a single message\. Unlike _API Composer_, it can also address [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) or [_Replicas_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica)\. A [_Scatter\-Gather_](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html) \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] broadcasts a copy of the incoming message to each recipient, thus it lacks a _Splitter_ \(though \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] seems to ignore this difference\)\. [_MapReduce_](https://en.wikipedia.org/wiki/MapReduce) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] is similar to _Scatter\-Gather_ except that it summarizes the results received in order to yield a single value instead of concatenating them\.

If an _API Composer_ needs to conduct sequential actions \(e\.g\. first get user id by user name, then get user data by user id\), it becomes a _Process Manager_ which may require some coding\.

An _API Composer_ is usually deployed as a part of an [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway)\.

Example: Microsoft has an [article](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) on aggregation\.

</details>
<details>
<summary>#### Process Manager, Orchestrator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Process Manager.png" alt="Process Manager" width=100% align="middle"/>

_Process Manager_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] \(referred simply as _Orchestrator_ in \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\) is a kind of _Facade_ that translates high\-level tasks into sequences of lower\-level steps\. This subtype of _Orchestrator_ receives a client request, stores its state, runs pre\-programmed request processing steps, and returns a response\. Each of the steps of a _Process Manager_ is similar to a whole task of an _API Composer_ in that it generates a set of parallel requests to internal services, waits for the results and stores them for the future use in the following steps or final response\. The scenarios it runs may branch on conditions\.

A _Process Manager_ may be implemented in a general\-purpose programming language, a declarative description for a third\-party tool, or a mixture thereof\.

A _Process Manager_ is usually a part of an [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway), [_Event Mediator_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator) or [_Enterprise Service Bus_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\.

Example: \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] provides several examples\.

</details>
<details>
<summary>#### \(Orchestrated\) Saga, Saga Orchestrator, Saga Execution Component, Transaction Script, Coordinator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Saga.png" alt="Saga" width=100% align="middle"/>

_\(Orchestrated_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]_\) Saga_ \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\], _Saga Orchestrator_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] or [_Saga Execution Component_](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) is a subtype of _Process Manager_ which is specialized in _distributed transactions_\.

An _Atomically Consistent Saga_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] \(which is the default meaning of the term\) comprises a pre\-programmed sequence of \{“do”, “undo”\} action pairs\. When it is run, it iterates through the “do” sequence till it either completes \(meaning that the transaction succeeded\) or fails\. A failed _Atomically Consistent Saga_ begins iterating through its “undo” sequence to roll back the changes that were already made\. In contrast, an _Eventually Consistent Saga_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] always retries its writes till all of them succeed\.

A _Saga_ is often programmed declaratively in a third\-party [_Saga Framework_](../Part_5_Implementation_Metapatterns/Microkernel.md#saga-engine) which can be integrated into any service that needs to run a _distributed transaction_\. However, it is quite likely that such a service itself is an [_Integration Service_](#integration-microservice-application-service) as it seems to [orchestrate](../Part_1_Foundations/Arranging_communication.md#orchestration) other services\.

A _Saga_ plays the roles of both _Facade_ by translating a single transaction request into a series of calls to the services’ APIs and _Mediator_ by keeping the states of the services consistent \(the transaction succeeds or fails as a whole\)\. Sometimes a _Saga_ may include requests to external services \(which are not parts of the system you are developing\)\.

A _Transaction Script_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp), [LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] is a procedure that executes a transaction, possibly over multiple databases \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\. Unlike a _Saga_, it is synchronous, written in a general programming language, and does not require a dedicated framework to run\. It operates database\(s\) directly while a _Saga_ usually sends commands to services\. A _Transaction Script_ may return data to its caller\.

_Coordinator_ \[[POSA3](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa2)\] is a generalized pattern for a component which manages multiple tasks \(e\.g\. software updates of multiple components\) to achieve “all or nothing” results \(if any update fails, other components are rolled back\)\.

Example: \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] investigates many kinds of _Sagas_ while \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] has a shorter description\.

</details>
<details>
<summary>#### Integration \(Micro\-\)Service, Application Service</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Integration Service.png" alt="Integration Service" width=100% align="middle"/>

An [_Integration Service_](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) is a full\-scale service \(often with a dedicated database\) that runs high\-level scenarios while delegating the bulk of the work to several other services \(remarkably, delegating to a single component forms [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\)\. Though an _Integration Service_ usually features both functions of _Orchestrator_, in a [_control_ system](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) its _Mediator_ role is more prominent while in [_processing_ software](../Part_1_Foundations/Four_kinds_of_software.md#computational-single-run-user-input) it is going to behave more like the _Facade_\. A system with an _Integration Service_ often resembles a shallow [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.

Example: Order Service in \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] seems to fit the description\.

</details>
### Variants of composite patterns

Several composite patterns involve an _Orchestrator_ and are dominated by its behavior:

<details>
<summary>#### API Gateway</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/API Gateway.png" alt="API Gateway" width=100% align="middle"/>

An _API Gateway_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a component that processes client requests \(and encapsulates an implementation of a client protocol\(s\)\) as a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(a kind of [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\) but also splits every client request into multiple requests to internal services as an _API Composer_ or _Process Manager_ \(which are _Orchestrators_\)\. It is a common pattern for backend solutions as it provides all the means to isolate the stable core of the system’s implementation from its fickle clients\. Usually a third\-party framework implements and colocates both its aspects, namely _Proxy_ and _Orchestrator_, thus simplifying deployment and improving latency\.

Example: a thorough article from [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)\.

</details>
<details>
<summary>#### Event Mediator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Event Mediator.png" alt="Event Mediator" width=100% align="middle"/>

_Event Mediator_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is an _orchestrating [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\. It not only receives requests from clients and turns each request into a multistep use case \(as a _Process Manager_\) but it also manages the deployed instances of services and acts as a medium which transports requests to the services and receives confirmations from them\. Moreover, unlike an ordinary _Middleware_, it seems to be aware of all of the kinds of messages in the system and which service each message must be forwarded to, resulting in overwhelming complexity concentrated in a single component which does not even follow the principle of separation of concerns\. \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] recommends building a hierarchy of _Event Mediators_ from several vendors, further complicating the architecture\.

Example: Mediator Topology in the chapter of \[[FSA](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.d09ykbr4tzvn)\] on Event\-Driven Architecture\.

</details>
<details>
<summary>#### Enterprise Service Bus \(ESB\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Enterprise Service Bus.png" alt="Enterprise Service Bus" width=100% align="middle"/>

[_Enterprise Service Bus_](https://www.confluent.io/learn/enterprise-service-bus/) \(_ESB_\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is an overgrown _Event Mediator_ that incorporates lots of [_cross\-cutting concerns_](https://en.wikipedia.org/wiki/Cross-cutting_concern), including protocol translation for which it utilizes at least one [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per service\. The combination of a central role in organizations and its complexity was among the main reasons for the demise of [_Enterprise Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa)\.

Example: Orchestration\-Driven Service\-Oriented Architecture in \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.

</details>
### Evolutions

Employing an _Orchestrator_ has two pitfalls:

- The system becomes slower because too much communication is involved\.
- A single _Orchestrator_ may grow too large and rigid\.


There is one way to counter the first point and more than one to solve the second:

- Subdivide the _Orchestrator_ by the system’s subdomains, forming [_Layered Services_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#orchestrated-threelayered-services) and minimizing network communication\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator to Layered Services.png" alt="Orchestrator to Layered Services" width=100% align="middle"/>

- Subdivide the _Orchestrator_ by the type of client, forming [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator to Backends for Frontends.png" alt="Orchestrator to Backends for Frontends" width=100% align="middle"/>

- Add another [_layer_](../Part_2_Basic_Metapatterns/Layers.md#layers) of orchestration\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator add Orchestrator.png" alt="Orchestrator add Orchestrator" width=100% align="middle"/>

- Build a [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator to Hierarchy.png" alt="Orchestrator to Hierarchy" width=100% align="middle"/>

### Summary

 An _Orchestrator_ distills the high\-level logic of your system and keeps it together in a layer which integrates other components\. However, the separation of business logic into two layers results in much communication which impairs performance\.

