## Backends for Frontends \(BFF\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Backends for Frontends.png" alt="Backends for Frontends" width=100% align="middle"/>

*Hire a local guide\.* Dedicate a service for every kind of client\.

<ins>Known as:</ins> Backends for Frontends \(BFF\), [Layered Microservice Architecture](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md)\.

<ins>Aspects:</ins>

- [Proxy](Part_3_Extension_Metapatterns/Proxy.md#proxy),
- [Orchestrator](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.


<ins>Variants:</ins> 

Applicable to:

- Proxies, 
- Orchestrators,
- Proxy \+ Orchestrator pairs,
- API Gateways,
- Event Mediators\.


<ins>Structure:</ins> A layer of integration services over a shared layer of core services\.

<ins>Type:</ins> Extension, derived from [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) and/or [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy)\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Clients become independent in protocols, workflows, and, to an extent, forces | No single place for cross\-cutting concerns |
| A specialized team and technology per client may be employed | More work for the DevOps team |
| The multiple *Orchestrators* are smaller and more cohesive than the original universal one |  |


<ins>References:</ins> The [original article](https://samnewman.io/patterns/architectural/bff/), a [smaller one](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) from Microsoft and an [excerpt](https://microservices.io/patterns/apigateway.html) from \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. Here are [reference diagrams](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md) from WSO2 \(notice multiple *Microgateway* \+ *Integration Microservice* pairs\)\.

If some aspect\(s\) of serving our system’s clients strongly vary by client type \(e\.g\. OLAP vs OLTP, user vs admin, buyer vs seller vs customer support\), it makes sense to use a dedicated component \(the titular *Backend for Frontend* or *BFF*\) per client type to encapsulate the variation\. Protocol variations call for multiple [*Proxies*](Part_3_Extension_Metapatterns/Proxy.md#proxy), workflow variations – for several [*Orchestrators*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), both coming together – for [*API Gateways*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) or *Proxy \+ Orchestrator* pairs\. It is even possible to vary the *BFF*’s programming language on a per client basis\. The drawback is that once the clients get their dedicated *BFFs* it becomes hard to share a common functionality between them, unless you are willing to add yet another new utility [*service*](Part_2_Basic_Metapatterns/Services.md#services) or [*layer*](Part_2_Basic_Metapatterns/Layers.md#layers) that can be used by each of them \(and that will strongly smell of [*SOA*](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)\)\.

<details>
<summary>

#### Performance
</summary>

As the multiple *Orchestrators* of *BFF* don’t intercommunicate, the pattern’s performance is identical to that of an [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator): it also slows down request processing in the general case but allows for several [specific optimizations](Part_3_Extension_Metapatterns/Orchestrator.md#performance), including direct communication channels between orchestrated [services](Part_2_Basic_Metapatterns/Services.md#services)\.

</details>
<details>
<summary>

#### Dependencies
</summary>

Each *BFF* depends on all the services it uses \(usually every service in the system\)\. The services themselves are likely to be independent, as is common in [*orchestrated* systems](Part_1_Foundations/Arranging_communication.md#orchestration)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Backends for Frontends.png" alt="Backends for Frontends" width=91% align="middle"/>

</details>
<details>
<summary>

#### Applicability
</summary>

*Backends for Frontends* are <ins>good</ins> for:

- *Multiple client protocols\.* Deploying a [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per protocol hides the variation from the underlying system\.
- *Multiple UIs\.* When you have one team per UI, each of them may [want to have](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) an API which they feel comfortable with\.
- *Drastically different workflows\.* Let each client\-facing development team own a component and choose the best fitting technologies and practices\.


*Backends for Frontends* <ins>should be avoided</ins> when:

- *The clients are mostly similar\.* It is hard to share code and functionality between *BFF*s\. If the clients have much in common, the shared aspects either find their place in a shared monolithic layer \(e\.g\. multiple client protocols call for multiple [*Gateways*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) but a shared [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) or are duplicated\. *BFF* may not be the best choice – use OOD \(conditions, factories, strategies, inheritance\) instead to handle the clients’ differences within a single codebase\.


</details>
<details>
<summary>

#### Relations
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/BFF.png" alt="BFF" width=100% align="middle"/>

*Backends for Frontends*:

- Extends [*Services*](Part_2_Basic_Metapatterns/Services.md#services) or rarely [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith), [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers), or [*Shards*](Part_2_Basic_Metapatterns/Shards.md#shards)\.
- Is derived from a client\-facing extension metapattern: [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator), or [*Event Mediator*](Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator)\.


</details>
### Variants

*Backends for Frontends* vary in the kind of component that gets dedicated to each client:

<details>
<summary>

#### Proxies
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Gateways.png" alt="BFF - Gateways" width=100% align="middle"/>

Dedicating a [*Gateway*](Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) per client is useful when the clients differ in the mode of access to the system \(protocols / encryption / authorization\) but not in workflows\.

Multiple *Adapters* match the literal meaning of *Backends for Frontends* – each UI team \([backend, mobile, desktop](https://www.thoughtworks.com/insights/blog/bff-soundcloud); or [end\-device\-specific](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) teams\) gets some code on the backend side to adapt the system’s API to its needs by building a new, probably more high\-level specialized API on top of it\.

</details>
<details>
<summary>

#### Orchestrators
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Orchestrators.png" alt="BFF - Orchestrators" width=100% align="middle"/>

An [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) per client makes sense if the clients use the system in completely unrelated ways, e\.g\. a shop’s customers have little to share with its administrators\.

</details>
<details>
<summary>

#### Proxy \+ Orchestrator pairs
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Gateways + Orchestrators.png" alt="BFF - Gateways + Orchestrators" width=100% align="middle"/>

Clients vary in both access mode \(protocol\) and workflow\. [*Orchestrators*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) or [*Proxies*](Part_3_Extension_Metapatterns/Proxy.md#proxy) may be reused if some kinds of clients share only protocol or application logic\.

</details>
<details>
<summary>

#### API Gateways
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - API gateways.png" alt="BFF - API gateways" width=100% align="middle"/>

Clients vary in access mode \(protocol\) and workflow and there is a third\-party [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway) framework which seems to fit your requirements off the shelf\.

</details>
<details>
<summary>

#### Event Mediators
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/3/BFF - Event mediators.png" alt="BFF - Event mediators" width=100% align="middle"/>

\[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] mentions that multiple [*Event Mediators*](Part_3_Extension_Metapatterns/Combined_Component.md#event-mediator) may be deployed in [*Event\-Driven Architecture*](Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) to split the codebase and improve stability\.

</details>
### Evolutions

*BFF*\-specific evolutions aim at sharing logic between the *BFF*s:

- The *BFF*s can be merged into a single [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) if their functionality becomes mostly identical\.
- A shared *orchestration [layer*](Part_2_Basic_Metapatterns/Layers.md#layers) with common functionality may be added for use by the *BFF*s\.
- A layer of *Integration Services* under the *BFF*s simplifies them by providing shared high\-level APIs for the resulting [*Cells*](Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.
- [*Sidecars*](Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] \(of [*Service Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#service-mesh)\) are a way to share libraries among the *BFF*s\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/3/BFF.png" alt="BFF" width=100% align="middle"/>

### Summary

*Backends for Frontends* assigns a [*Proxy*](Part_3_Extension_Metapatterns/Proxy.md#proxy) and/or an [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) per each kind of a system’s client to encapsulate client\-specific use cases and protocols\. The drawback is that there is no decent way for sharing functionality between the *BFF*s\.

