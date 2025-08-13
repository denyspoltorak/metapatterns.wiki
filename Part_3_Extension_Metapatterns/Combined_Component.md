## Combined Component

_Jack of all trades\._ Use third\-party software which covers multiple concerns\.

<ins>Aspects:</ins> those of the individual components it combines\.

<ins>Variants:</ins> 

- Message Bus \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\], 
- API Gateway \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\], 
- Event Mediator \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], 
- Persistent Event Log / Shared Event Store,
- Front Controller \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](../Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\],
- [Enterprise Service Bus](https://www.confluent.io/learn/enterprise-service-bus/) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Service Mesh \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- Middleware of Space\-Based Architecture \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.


<ins>Structure:</ins> Two or more \(usually\) extension patterns combined into a single component\.

<ins>Type:</ins> Extension\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Works off the shelf | Is yet another technology to learn |
| Improved latency | May not be flexible enough for your needs |
| Less DevOps effort | May become overcomplicated |


<ins>References:</ins> Mostly \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) on _API Gateway_, \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] on _Shared Event Store_\.

Two or three metapatterns may be blended together into a _Combined Component_ which is usually a ready\-to\-use framework which tries to cover \(and subtly create\) as many project needs as possible to make sure it will never be dropped from the project\. On one hand, such a framework may provide a significant boost to the speed of development\. On the other – it is going to force you into its own area of applicability and keep you bound within it\.

<details>
<summary>#### Performance</summary>

A _Combined Component_ tends to improve performance as it removes the network hop\(s\) and data serialization between the components it replaces\. It is also likely to be highly optimized\. However, that matters if you really need all the functionality you are provided with, otherwise you may end up running a piece of software which is too complex and slow for the tasks at hand\.

</details>
<details>
<summary>#### Dependencies</summary>

A _Combined Component_ has all the dependencies of its constituent patterns\.

</details>
<details>
<summary>#### Applicability</summary>

_Combined patterns_ <ins>work well</ins> for:

- _Series of similar projects\._ If your team is experienced with the technology and knows its pitfalls, it will be used efficiently and safely\.
- _Small\- to medium\-sized domains\._ An off\-the\-shelf framework relieves you of infrastructure concerns\. No thinking, no decisions, no time wasted\.


_Combined patterns_ <ins>are better avoided</ins> in:

- _Research and development\._ You may find that the technology chosen is too limiting or a wrong fit for your needs after it has already been deeply integrated into your code and infrastructure\.
- _Large projects_\. Most of the combined patterns include an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) which tends to grow unmanageably large \(requiring [some kind of division](../Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined)\) as the project advances\.
- _Long\-running projects_\. You are very likely to step right into _vendor lock\-in_\. The industry will evolve, leaving you with the obsolete technology you have chosen and integrated\.


</details>
### Variants

Combined components vary in their structure and properties:

<details>
<summary>#### Message Bus</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Message Bus.png" alt="Message Bus" width=100% align="middle"/>

A _Message Bus_ \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] is a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) which employs an [_Adapter_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per [_service_](../Part_2_Basic_Metapatterns/Services.md#services) allowing services that differ in protocols to intercommunicate\.

</details>
<details>
<summary>#### API Gateway</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - API Gateway.png" alt="Multifunctional - API Gateway" width=100% align="middle"/>

_API Gateway_ \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a component which processes client requests \(and encapsulates the client protocol\(s\)\) much like a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(a kind of [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\) but it also splits each client request into multiple requests to the underlying services like an [_API Composer_](../Part_3_Extension_Metapatterns/Orchestrator.md#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) or a [_Process Manager_](../Part_3_Extension_Metapatterns/Orchestrator.md#process-manager-orchestrator) \([_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\.

If the orchestration logic of an _API Gateway_ needs to become more complex, it makes sense to split it into a separate _Gateway_ and _Orchestrator_, rewriting the latter as a custom [_Application Service_](../Part_3_Extension_Metapatterns/Orchestrator.md#integration-microservice-application-service)\. When there are multiple types of clients that strongly differ in workflows and protocols, one _API Gateway_ per client type is used, resulting in [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\. A [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) relies on _API Gateways_ for isolation of its [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.

Example: a thorough article from [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)\.

</details>
<details>
<summary>#### Event Mediator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Event Mediator.png" alt="Multifunctional - Event Mediator" width=100% align="middle"/>

An _Event Mediator_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is an _orchestrating [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\. It not only receives requests from clients and turns each request into a multi\-step use case \(as does [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) but it also manages instances of the services and acts as the medium which calls them\. Moreover, it seems to be aware of all the kinds of messages in the system and which service each message must be forwarded to, resulting in an overwhelming complexity concentrated in a single component which does not even follow the separation of concerns principle\. \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] proposes countering that by using multiple _Event Mediators_ [split over the following dimensions](../Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined):

- Client applications or bounded contexts, dividing the _Event Mediator_’s responsibility by subdomain\.
- Complexity of a use case, with simple scenarios handled by a simple first\-line _Event Mediator_ and the more complicated scenarios being forwarded to second\- and third\-line _Event Mediators_ which employ advanced [_orchestration engines_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.


Either case, strangely, results in multiple _Middlewares_ connected to the same set of [services](../Part_2_Basic_Metapatterns/Services.md#services)\.

The _Event Mediator_ pattern seems to be well established but, obviously, it may become quite messy for larger projects with nontrivial interactions\. Such cases may also be solved by separating the _Middleware_ from the _Orchestrator_ and [dividing the latter](../Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined) into [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) or [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc)\.

Example: Mediator Topology in the \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] chapter on Event\-Driven Architecture\.

</details>
<details>
<summary>#### Persistent Event Log, Shared Event Store</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Shared Event Store.png" alt="Multifunctional - Shared Event Store" width=100% align="middle"/>

When a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) grants long\-term persistence, it becomes a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. This may happen to an _Event Log_ which implements interservice communication\.

On the other hand, a shared _Event Store_, which persists changes of internal state of services and replaces the services’ databases, may be extended to store interservice events, taking the role of a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware)\.

Either case makes changing the event schema troublesome because either all the services that read the event will need to support multiple \(historical\) schemas or you’ll have to overwrite the entire event history, translating the old schema into a new one\.

Example: \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] shows this implemented with Apache Kafka\.

</details>
<details>
<summary>#### Front Controller</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Front Controller.png" alt="Front Controller" width=100% align="middle"/>

_Front Controller_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5) but [not](../Part_6_Analytics/Ambiguous_patterns.md#front-controller) [PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] is the name for the first \(client\-facing\) service of a [_pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) in [_Choreographed Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) when that service collects information about the status of each request it has processed and forwarded down the _pipeline\._ The status is received by listening for notifications from the downstream services and is readily available for the _Front Controller_’s clients, resembling the function of [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh) \([_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\) and [_Application Service_](../Part_3_Extension_Metapatterns/Orchestrator.md#integration-microservice-application-service) \([_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\.

</details>
<details>
<summary>#### Enterprise Service Bus \(ESB\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Enterprise Service Bus.png" alt="Multifunctional - Enterprise Service Bus" width=100% align="middle"/>

An [_Enterprise Service Bus_](https://www.confluent.io/learn/enterprise-service-bus/) \(_ESB_\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a mixture of _Message Bus_ \(with a stack of _Adapters_ per service\) and _Event Mediator_ \(built\-in _Orchestrator_\) which turns this kind of [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) into the core of the system\. The combination of a central role in organizations and its complexity was among the main reasons for the demise of [_Enterprise Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\.

Example: Orchestration\-Driven Service\-Oriented Architecture in \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], [how it is born](http://memeagora.blogspot.com/2009/01/tactics-vs-strategy-soa-tarpit-of.html) and [how it dies](http://memeagora.blogspot.com/2009/03/triumph-of-hope-over-reason-soa-tarpit.html) by Neal Ford\.

</details>
<details>
<summary>#### Service Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Service Mesh.png" alt="Multifunctional - Service Mesh" width=100% align="middle"/>

A _Service Mesh_ \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) that employs one or more [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] per service as a place for _cross\-cutting concerns_ \(logging, observability, encryption, protocol translation\)\. A service accesses its _Sidecar_ without performance and stability penalties as they are running on the same machine\. The totality of deployed _Sidecars_ makes a system\-wide virtual layer of shared libraries: though the _Sidecars_ are physically separate, they are often identical and stateless, so that a service that accesses one _Sidecar_ may be thought of as accessing all of them\.

A _Service [Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) is also responsible for dynamic scaling \(it creates new instances if the load increases and destroys them if they become idle\) and failure recovery of the services\. Last but not least, it provides a messaging infrastructure for the [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) to intercommunicate\.

</details>
<details>
<summary>#### Middleware of Space\-Based Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Multifunctional - Space-Based Architecture.png" alt="Multifunctional - Space-Based Architecture" width=100% align="middle"/>

[_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] relies on the most complex _Middleware_ known – it incorporates all four of the _extension metapatterns_:

- The _Messaging Grid_ is a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) \(combination of [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [_Dispatcher_](../Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), and [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler)\) that receives, preprocesses, and persists client requests\. Simple requests are forwarded to a less loaded _Processing Unit_ \(service with business logic\) while complex ones go to the _Processing Grid_\.
- A _Processing Grid_ is an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) which manages multi\-step workflows for complex requests\.
- A [_Data Grid_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) is a [distributed](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) in\-memory [database](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\. It is built of caching nodes which are co\-located with instances of _Processing Units_, making the database access extremely fast\. However, the speed and scalability is paid for with stability – any data in RAM is prone to disappearing\. Therefore the _Data Grid_ backs up all the changes to a slower _Persistent Database_\.
- A _Deployment Manager_ is a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) that creates and destroys instances of _Processing Units_ \(which are paired to the nodes of the _Data Grid_\), just like [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) does for [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) \(which are paired to [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\)\. However, in contrast to _Service Mesh_, it does not provide a messaging infrastructure because _Processing Units_ communicate by [sharing data](../Part_1_Foundations/Arranging_communication.md#shared-data) via the _Data Grid_, not by sending messages\.


The four layers of the _Space\-Based Architecture_’s _Middleware_ are reasonably independent\. Together they make a system that is both more scalable and more complex than _Microservices_\.

</details>
### Evolutions

The patterns that involve [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) \(_API Gateway_, _Event Mediator_ and _Enterprise Service Bus_\) may allow for most of the evolutions of [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) by deploying multiple instances of the _Combined Component_ which differ in orchestration logic\. There is also one unique evolution:

- Replace the _Combined Component_ with several specialized ones


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Multifunctional_ Split.png" alt="Multifunctional: Split" width=100% align="middle"/>

### Summary

A _Combined Component_ is a ready\-to\-use framework that may speed up development but will likely constrain your project to follow its guidelines with no regard to your real needs\.

