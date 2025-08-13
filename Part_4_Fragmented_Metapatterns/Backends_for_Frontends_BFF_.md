## Backends for Frontends \(BFF\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Backends for Frontends.png" alt="Backends for Frontends" width=100% align="middle"/>

_Hire a local guide\._ Dedicate a service for every kind of client\.

<ins>Known as:</ins> Backends for Frontends \(BFF\), [Layered Microservice Architecture](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md)\.

<ins>Aspects:</ins>

- [Proxy](../Part_3_Extension_Metapatterns/Proxy.md#proxy),
- [Orchestrator](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.


<ins>Variants:</ins> 

Applicable to:

- Proxies, 
- Orchestrators,
- Proxy \+ Orchestrator pairs,
- API Gateways,
- Event Mediators\.


<ins>Structure:</ins> A layer of integration services over a shared layer of core services\.

<ins>Type:</ins> Extension, derived from [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) and/or [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Clients become independent in protocols, workflows, and, to an extent, forces | No single place for cross\-cutting concerns |
| A specialized team and technology per client may be employed | More work for the DevOps team |
| The multiple _Orchestrators_ are smaller and more cohesive than the original universal one |  |


<ins>References:</ins> The [original article](https://samnewman.io/patterns/architectural/bff/), a [smaller one](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) from Microsoft and an [excerpt](https://microservices.io/patterns/apigateway.html) from \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. Here are [reference diagrams](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md) from WSO2 \(notice multiple _Microgateway_ \+ _Integration Microservice_ pairs\)\.

If some aspect\(s\) of serving our system’s clients strongly vary by client type \(e\.g\. OLAP vs OLTP, user vs admin, buyer vs seller vs customer support\), it makes sense to use a dedicated component \(the titular _Backend for Frontend_ or _BFF_\) per client type to encapsulate the variation\. Protocol variations call for multiple [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), workflow variations – for several [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), both coming together – for [_API Gateways_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) or _Proxy \+ Orchestrator_ pairs\. It is even possible to vary the _BFF_’s programming language on a per client basis\. The drawback is that once the clients get their dedicated _BFFs_ it becomes hard to share a common functionality between them, unless you are willing to add yet another new utility [_service_](../Part_2_Basic_Metapatterns/Services.md#services) or [_layer_](../Part_2_Basic_Metapatterns/Layers.md#layers) that can be used by each of them \(and that will strongly smell of [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\)\.

<details>
<summary>#### Performance</summary>

As the multiple _Orchestrators_ of _BFF_ don’t intercommunicate, the pattern’s performance is identical to that of an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator): it also slows down request processing in the general case but allows for several [specific optimizations](../Part_3_Extension_Metapatterns/Orchestrator.md#performance), including direct communication channels between orchestrated [services](../Part_2_Basic_Metapatterns/Services.md#services)\.

</details>
<details>
<summary>#### Dependencies</summary>

Each _BFF_ depends on all the services it uses \(usually every service in the system\)\. The services themselves are likely to be independent, as is common in [_orchestrated_ systems](../Part_1_Foundations/Arranging_communication.md#orchestration)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Backends for Frontends.png" alt="Backends for Frontends" width=91% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Backends for Frontends_ are <ins>good</ins> for:

- _Multiple client protocols\._ Deploying a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per protocol hides the variation from the underlying system\.
- _Multiple UIs\._ When you have one team per UI, each of them may [want to have](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) an API which they feel comfortable with\.
- _Drastically different workflows\._ Let each client\-facing development team own a component and choose the best fitting technologies and practices\.


_Backends for Frontends_ <ins>should be avoided</ins> when:

- _The clients are mostly similar\._ It is hard to share code and functionality between _BFF_s\. If the clients have much in common, the shared aspects either find their place in a shared monolithic layer \(e\.g\. multiple client protocols call for multiple [_Gateways_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) but a shared [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) or are duplicated\. _BFF_ may not be the best choice – use OOD \(conditions, factories, strategies, inheritance\) instead to handle the clients’ differences within a single codebase\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/BFF.png" alt="BFF" width=100% align="middle"/>

_Backends for Frontends_:

- Extends [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) or rarely [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers), or [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards)\.
- Is derived from a client\-facing extension metapattern: [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator), or [_Event Mediator_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator)\.


</details>
### Variants

_Backends for Frontends_ vary in the kind of component that gets dedicated to each client:

<details>
<summary>#### Proxies</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Gateways.png" alt="BFF - Gateways" width=100% align="middle"/>

Dedicating a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per client is useful when the clients differ in the mode of access to the system \(protocols / encryption / authorization\) but not in workflows\.

Multiple _Adapters_ match the literal meaning of _Backends for Frontends_ – each UI team \([backend, mobile, desktop](https://www.thoughtworks.com/insights/blog/bff-soundcloud); or [end\-device\-specific](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) teams\) gets some code on the backend side to adapt the system’s API to its needs by building a new, probably more high\-level specialized API on top of it\.

</details>
<details>
<summary>#### Orchestrators</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Orchestrators.png" alt="BFF - Orchestrators" width=100% align="middle"/>

An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) per client makes sense if the clients use the system in completely unrelated ways, e\.g\. a shop’s customers have little to share with its administrators\.

</details>
<details>
<summary>#### Proxy \+ Orchestrator pairs</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Gateways + Orchestrators.png" alt="BFF - Gateways + Orchestrators" width=100% align="middle"/>

Clients vary in both access mode \(protocol\) and workflow\. [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) or [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) may be reused if some kinds of clients share only protocol or application logic\.

</details>
<details>
<summary>#### API Gateways</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - API gateways.png" alt="BFF - API gateways" width=100% align="middle"/>

Clients vary in access mode \(protocol\) and workflow and there is a third\-party [_API Gateway_](../Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) framework which seems to fit your requirements off the shelf\.

</details>
<details>
<summary>#### Event Mediators</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Event mediators.png" alt="BFF - Event mediators" width=100% align="middle"/>

\[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] mentions that multiple [_Event Mediators_](../Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator) may be deployed in [_Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) to split the codebase and improve stability\.

</details>
### Evolutions

_BFF_\-specific evolutions aim at sharing logic between the _BFF_s:

- The _BFF_s can be merged into a single [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) if their functionality becomes mostly identical\.
- A shared _orchestration [layer_](../Part_2_Basic_Metapatterns/Layers.md#layers) with common functionality may be added for use by the _BFF_s\.
- A layer of _Integration Services_ under the _BFF_s simplifies them by providing shared high\-level APIs for the resulting [_Cells_](../Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.
- [_Sidecars_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] \(of [_Service Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh)\) are a way to share libraries among the _BFF_s\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/BFF.png" alt="BFF" width=100% align="middle"/>

### Summary

_Backends for Frontends_ assigns a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) and/or an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) per each kind of a system’s client to encapsulate client\-specific use cases and protocols\. The drawback is that there is no decent way for sharing functionality between the _BFF_s\.

