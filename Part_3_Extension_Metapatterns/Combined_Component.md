## Combined Component

*Jack of all trades\.* Use third\-party software which covers multiple concerns\.

<ins>Aspects:</ins> those of the individual components it combines\.

<ins>Variants:</ins> 

- Message Bus \[[EIP](Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\], 
- API Gateway \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], 
- Event Mediator \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], 
- Persistent Event Log / Shared Event Store,
- Front Controller \[[SAHP](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\],
- [Enterprise Service Bus](https://www.confluent.io/learn/enterprise-service-bus/) \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Service Mesh \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Middleware of Space\-Based Architecture \[[SAP](Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Structure:</ins> Two or more \(usually\) extension patterns combined into a single component\.

<ins>Type:</ins> Extension\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Works off the shelf | Is yet another technology to learn |
| Improved latency | May not be flexible enough for your needs |
| Less DevOps effort | May become overcomplicated |


<ins>References:</ins> Mostly \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) on *API Gateway*, \[[DEDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] on *Shared Event Store*\.

Two or three metapatterns may be blended together into a *Combined Component* which is usually a ready\-to\-use framework which tries to cover \(and subtly create\) as many project needs as possible to make sure it will never be dropped from the project\. On one hand, such a framework may provide a significant boost to the speed of development\. On the other – it is going to force you into its own area of applicability and keep you bound within it\.

<details>
<summary>

#### Performance
</summary>

A *Combined Component* tends to improve performance as it removes the network hop\(s\) and data serialization between the components it replaces\. It is also likely to be highly optimized\. However, that matters if you really need all the functionality you are provided with, otherwise you may end up running a piece of software which is too complex and slow for the tasks at hand\.

</details>
<details>
<summary>

#### Dependencies
</summary>

A *Combined Component* has all the dependencies of its constituent patterns\.

</details>
<details>
<summary>

#### Applicability
</summary>

*Combined patterns* <ins>work well</ins> for:

- *Series of similar projects\.* If your team is experienced with the technology and knows its pitfalls, it will be used efficiently and safely\.
- *Small\- to medium\-sized domains\.* An off\-the\-shelf framework relieves you of infrastructure concerns\. No thinking, no decisions, no time wasted\.


*Combined patterns* <ins>are better avoided</ins> in:

- *Research and development\.* You may find that the technology chosen is too limiting or a wrong fit for your needs after it has already been deeply integrated into your code and infrastructure\.
- *Large projects*\. Most of the combined patterns include an [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) which tends to grow unmanageably large \(requiring [some kind of division](Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined)\) as the project advances\.
- *Long\-running projects*\. You are very likely to step right into *vendor lock\-in*\. The industry will evolve, leaving you with the obsolete technology you have chosen and integrated\.


</details>
### Variants

Combined components vary in their structure and properties:

<details>
<summary>

#### Message Bus
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Message Bus.png" alt="Message Bus" width=100% align="middle"/>

A *Message Bus* \[[EIP](Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] is a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) which employs an [*Adapter*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per [*service*](Part_2_Basic_Metapatterns/Services.md#services) allowing services that differ in protocols to intercommunicate\.

</details>
<details>
<summary>

#### API Gateway
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - API Gateway.png" alt="Multifunctional - API Gateway" width=100% align="middle"/>

*API Gateway* \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a component which processes client requests \(and encapsulates the client protocol\(s\)\) much like a [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(a kind of [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy)\) but it also splits each client request into multiple requests to the underlying services like an [*API Composer*](Part_3_Extension_Metapatterns/Orchestrator.md#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) or a [*Process Manager*](Part_3_Extension_Metapatterns/Orchestrator.md#process-manager-orchestrator) \([*Orchestrators*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\.

If the orchestration logic of an *API Gateway* needs to become more complex, it makes sense to split it into a separate *Gateway* and *Orchestrator*, rewriting the latter as a custom [*Application Service*](Part_3_Extension_Metapatterns/Orchestrator.md#integration-microservice-application-service)\. When there are multiple types of clients that strongly differ in workflows and protocols, one *API Gateway* per client type is used, resulting in [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\. A [*Cell\-Based Architecture*](Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) relies on *API Gateways* for isolation of its [*Cells*](Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.

Example: a thorough article from [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)\.

</details>
<details>
<summary>

#### Event Mediator
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Event Mediator.png" alt="Multifunctional - Event Mediator" width=100% align="middle"/>

An *Event Mediator* \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is an *orchestrating [Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\. It not only receives requests from clients and turns each request into a multi\-step use case \(as does [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) but it also manages instances of the services and acts as the medium which calls them\. Moreover, it seems to be aware of all the kinds of messages in the system and which service each message must be forwarded to, resulting in an overwhelming complexity concentrated in a single component which does not even follow the separation of concerns principle\. \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] proposes countering that by using multiple *Event Mediators* [split over the following dimensions](Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined):

- Client applications or bounded contexts, dividing the *Event Mediator*’s responsibility by subdomain\.
- Complexity of a use case, with simple scenarios handled by a simple first\-line *Event Mediator* and the more complicated scenarios being forwarded to second\- and third\-line *Event Mediators* which employ advanced [*orchestration engines*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.


Either case, strangely, results in multiple *Middlewares* connected to the same set of [services](Part_2_Basic_Metapatterns/Services.md#services)\.

The *Event Mediator* pattern seems to be well established but, obviously, it may become quite messy for larger projects with nontrivial interactions\. Such cases may also be solved by separating the *Middleware* from the *Orchestrator* and [dividing the latter](Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined) into [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) or [*Top\-Down Hierarchy*](Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.

Example: Mediator Topology in the \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] chapter on Event\-Driven Architecture\.

</details>
<details>
<summary>

#### Persistent Event Log, Shared Event Store
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Shared Event Store.png" alt="Multifunctional - Shared Event Store" width=100% align="middle"/>

When a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) grants long\-term persistence, it becomes a [*Shared Repository*](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. This may happen to an *Event Log* which implements interservice communication\.

On the other hand, a shared *Event Store*, which persists changes of internal state of services and replaces the services’ databases, may be extended to store interservice events, taking the role of a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\.

Either case makes changing the event schema troublesome because either all the services that read the event will need to support multiple \(historical\) schemas or you’ll have to overwrite the entire event history, translating the old schema into a new one\.

Example: \[[DEDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] shows this implemented with Apache Kafka\.

</details>
<details>
<summary>

#### Front Controller
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Front Controller.png" alt="Front Controller" width=100% align="middle"/>

*Front Controller* \[[SAHP](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] is the name for the first \(client\-facing\) service of a [*pipeline*](Part_2_Basic_Metapatterns/Pipeline.md#pipeline) in [*Choreographed Event\-Driven Architecture*](Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) when that service collects information about the status of each request it has processed and forwarded down the *pipeline\.* The status is received by listening for notifications from the downstream services and is readily available for the *Front Controller*’s clients, resembling the function of [*Query Service*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \([*Polyglot Persistence*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\) and [*Application Service*](Part_3_Extension_Metapatterns/Orchestrator.md#integration-microservice-application-service) \([*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\.

</details>
<details>
<summary>

#### Enterprise Service Bus \(ESB\)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Enterprise Service Bus.png" alt="Multifunctional - Enterprise Service Bus" width=100% align="middle"/>

An [*Enterprise Service Bus*](https://www.confluent.io/learn/enterprise-service-bus/) \(*ESB*\) \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a mixture of *Message Bus* \(with a stack of *Adapters* per service\) and *Event Mediator* \(built\-in *Orchestrator*\) which turns this kind of [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) into the core of the system\. The combination of a central role in organizations and its complexity was among the main reasons for the demise of [*Enterprise Service\-Oriented Architecture*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\.

Example: Orchestration\-Driven Service\-Oriented Architecture in \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], [how it is born](http://memeagora.blogspot.com/2009/01/tactics-vs-strategy-soa-tarpit-of.html) and [how it dies](http://memeagora.blogspot.com/2009/03/triumph-of-hope-over-reason-soa-tarpit.html) by Neal Ford\.

</details>
<details>
<summary>

#### Service Mesh
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Service Mesh.png" alt="Multifunctional - Service Mesh" width=100% align="middle"/>

A *Service Mesh* \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) that employs one or more [*Sidecars*](Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] per service as a place for *cross\-cutting concerns* \(logging, observability, encryption, protocol translation\)\. A service accesses its *Sidecar* without performance and stability penalties as they are running on the same machine\. The totality of deployed *Sidecars* makes a system\-wide virtual layer of shared libraries: though the *Sidecars* are physically separate, they are often identical and stateless, so that a service that accesses one *Sidecar* may be thought of as accessing all of them\.

A *Service [Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#mesh) is also responsible for dynamic scaling \(it creates new instances if the load increases and destroys them if they become idle\) and failure recovery of the services\. Last but not least, it provides a messaging infrastructure for the [*Microservices*](Part_2_Basic_Metapatterns/Services.md#microservices) to intercommunicate\.

</details>
<details>
<summary>

#### Middleware of Space\-Based Architecture
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Space-Based Architecture.png" alt="Multifunctional - Space-Based Architecture" width=100% align="middle"/>

[*Space\-Based Architecture*](Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) \[[SAP](Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] relies on the most complex *Middleware* known – it incorporates all four of the *extension metapatterns*:

- The *Messaging Grid* is a [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy) \(combination of [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [*Dispatcher*](Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), and [*Load Balancer*](Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler)\) that receives, preprocesses, and persists client requests\. Simple requests are forwarded to a less loaded *Processing Unit* \(service with business logic\) while complex ones go to the *Processing Grid*\.
- A *Processing Grid* is an [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) which manages multi\-step workflows for complex requests\.
- A [*Data Grid*](Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) is a [distributed](Part_5_Implementation_Metapatterns/Mesh.md#mesh) in\-memory [database](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. It is built of caching nodes which are co\-located with instances of *Processing Units*, making the database access extremely fast\. However, the speed and scalability is paid for with stability – any data in RAM is prone to disappearing\. Therefore the *Data Grid* backs up all the changes to a slower *Persistent Database*\.
- A *Deployment Manager* is a [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) that creates and destroys instances of *Processing Units* \(which are paired to the nodes of the *Data Grid*\), just like [*Service Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) does for [*Microservices*](Part_2_Basic_Metapatterns/Services.md#microservices) \(which are paired to [*Sidecars*](Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\)\. However, in contrast to *Service Mesh*, it does not provide a messaging infrastructure because *Processing Units* communicate by [sharing data](Part_1_Foundations/Arranging_communication.md#shared-data) via the *Data Grid*, not by sending messages\.


The four layers of the *Space\-Based Architecture*’s *Middleware* are reasonably independent\. Together they make a system that is both more scalable and more complex than *Microservices*\.

</details>
### Evolutions

The patterns that involve [*orchestration*](Part_1_Foundations/Arranging_communication.md#orchestration) \(*API Gateway*, *Event Mediator* and *Enterprise Service Bus*\) may allow for most of the evolutions of [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) by deploying multiple instances of the *Combined Component* which differ in orchestration logic\. There is also one unique evolution:

- Replace the *Combined Component* with several specialized ones


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Multifunctional_ Split.png" alt="Multifunctional: Split" width=100% align="middle"/>

### Summary

A *Combined Component* is a ready\-to\-use framework that may speed up development but will likely constrain your project to follow its guidelines with no regard to your real needs\.

