## Proxy

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Proxy.png" alt="Proxy" width=100% align="middle"/>

*Should I build the wall?* A layer of indirection between your system and its clients\.

<ins>Known as:</ins> Proxy \[[GoF](Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\]\.

<ins>Aspects:</ins>

- Routing,
- Offloading\.


<ins>Variants:</ins>

By [transparency](https://community.f5.com/kb/technicalarticles/what-is-a-proxy/282718):

- Full Proxy,
- Half\-Proxy\.


By placement:

- Separate deployment,
- On the system side: Sidecar \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\],
- On the client side: Ambassador \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\.


By function:

- Firewall / [\(API\) Rate Limiter](https://testfully.io/blog/api-rate-limit/) / API Throttling,
- Response Cache / [Read\-Through Cache](https://www.enjoyalgorithms.com/blog/read-through-caching-strategy) / [Write\-Through Cache](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy) / [Write\-Behind Cache](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern) / Cache \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Caching Layer \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Distributed Cache / Replicated Cache,
- [Load Balancer](https://en.wikipedia.org/wiki/Load_balancing_(computing)) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Sharding Proxy \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [Cell Router](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/cell-routing.html) / Messaging Grid \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] / Scheduler, 
- Dispatcher \[[POSA1](Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] / [Reverse Proxy](https://traefik.io/blog/reverse-proxy-vs-ingress-controller-vs-api-gateway/) / [Ingress Controller](https://traefik.io/blog/reverse-proxy-vs-ingress-controller-vs-api-gateway/) / [Edge Service](https://medium.com/knerd/api-infrastructure-at-knewton-whats-in-an-edge-service-51a3777aeb41) / [Microgateway](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md), 
- Adapter \[[GoF](Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Anticorruption Layer \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] / Open Host Service \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] / Gateway \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] / Message Translator \[[EIP](Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [POSA4](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] / [API Service](https://backendless.com/what-is-api-as-a-service/) / [Cell Gateway](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) / \(inexact\) Backend for Frontend / [Hardware Abstraction Layer](https://en.wikipedia.org/wiki/Hardware_abstraction) \(HAL\) / [Operating System Abstraction Layer](https://en.wikipedia.org/wiki/Operating_system_abstraction_layer) \(OSAL\) / Platform Abstraction Layer \(PAL\) / [Database Abstraction Layer](https://en.wikipedia.org/wiki/Database_abstraction_layer) \(DBAL or DAL\) / Database Access Layer \[[POSA4](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] / Data Mapper \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] / [Repository](https://martinfowler.com/eaaCatalog/repository.html) \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp), [DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.
- \(with [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) API Gateway \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\]\. 


See also [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) \(a *Gateway* per client type\)\.

<ins>Structure:</ins> A layer that pre\-processes and/or routes user requests\.

<ins>Type:</ins> Extension\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Separates cross\-cutting concerns from the services | A single point of failure |
| Decouples the system from its clients | Most proxies degrade latency |
| Low attack surface |  |
| Available off the shelf |  |


<ins>References:</ins> Half of \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] is about the use of *Proxies*\. See also: \[[POSA4](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] on *Proxy*; [Chris Richardson](https://microservices.io/patterns/apigateway.html) and [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) on *API Gateway*; [Martin Fowler](https://martinfowler.com/articles/gateway-pattern.html) on *Gateway*, *Facade* and *API Gateway*\.

A *Proxy* stands between a \(sub\)system’s implementation and its users\. It receives a request from a client, does some pre\-processing, then forwards the request to a lower\-level component\. In other words, a *Proxy* encapsulates selected aspects of the system’s communication with its clients by serving as yet another layer of indirection\. It may also decouple the system’s internals from changes in the public protocol\. The [main functions](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) of a proxy include:

- *Routing* – a *Proxy* tracks addresses of deployed instances of the system’s components and is able to forward a client’s request to the [*shard*](Part_2_Basic_Metapatterns/Shards.md#shards) or [*service*](Part_2_Basic_Metapatterns/Services.md#services) which can handle it\. Clients need to know only the public address of the *Proxy*\. A *Proxy* may also respond on its own if the request is invalid or there is a matching response in the *Proxy*’s cache\.
- *Offloading* – a *Proxy* may implement generic aspects \([*cross\-cutting concerns*](https://en.wikipedia.org/wiki/Cross-cutting_concern)\) of the system’s public interface, such as authentication, authorisation, encryption, request logging, web protocol support, etc\. which would otherwise need to be implemented by the underlying system components\. That allows for the services to concentrate on what you write them for – the business logic\.


<details>
<summary>

#### Performance
</summary>

Most kinds of proxies trade latency \(the extra network hop\) for some other quality:

- A [*Firewall*](#firewall-api-rate-limiter-api-throttling) slows down processing of good requests but *protects* the system from attacks\.
- Both a [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) and a [*Dispatcher*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) allow for the use of multiple servers \(with identical or specialized components, correspondingly\) to improve the system’s *throughput* but they still add to the minimum latency\.
- An [*Adapter*](#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) adds *compatibility* but its latency cost is higher than with other *Proxies* as it not only forwards the original message but also changes its payload – an activity which involves data processing and serialization\.


A [*Cache*](#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache) is a bit weird in that respect\. It improves latency and throughput for repeated requests but degrades latency for unique ones\. Furthermore, it is often colocated with some other kind of *Proxy* to avoid the extra network hop between the *Proxies*, which makes caching almost free in terms of latency\.

</details>
<details>
<summary>

#### Dependencies
</summary>

*Proxies* widely vary in their functionality and level of intrusiveness\. The most generic proxies, like *Firewalls*, may not know anything about the system or its clients\. A *Response Cache* or *Adapter* must parse incoming messages, thus it depends on the communication protocol and message format\. A *Load Balancer* or *Dispatcher* is aware of both the protocol and system composition\.

In fact, because *Proxies* tend to have their dependencies configured on startup or through their APIs, there is no need to modify the code of a *Proxy* each time something changes in the underlying system\.

</details>
<details>
<summary>

#### Applicability
</summary>

*Proxy* <ins>helps</ins> with:

- *Multi\-component systems\.* Having multiple types and/or instances of services means there is a need to know the components’ addresses to access them\. A *Proxy* encapsulates that knowledge and may also provide other common functionality as an extra benefit\.
- *Dynamic scaling or sharding\.* The *Proxy* both knows the system’s structure \(the address of each instance of a service\) and delivers user requests, thus it is the place to implement *sharding* \(when a service instance is [dedicated to a subset of users](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition)\) or *load balancing* \(when any service instance can [serve any user](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue)\) and even manage the size of the service instance *Pool*\.
- *Multiple client protocols*\. When the *Proxy* is the endpoint for the system’s users it may translate multiple external \(user\-facing\) protocols into a unified internal representation\.
- *System security\.* Though a *Proxy* does not make a system more secure, it takes away the burden of security considerations from the services which implement the business logic, improving the separation of concerns and making the system components more simple and stupid\. An off\-the\-shelf *Proxy* may be less vulnerable compared to in\-house services \(but don’t disregard [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity)\!\)\.


*Proxy* <ins>hurts</ins>:

- *Critical real\-time paths\.* It adds an extra hop in request processing, increasing latency for thoroughly optimized use cases\. Such requests may need to bypass *Proxies*\.


</details>
<details>
<summary>

#### Relations
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Proxy.png" alt="Proxy" width=100% align="middle"/>

*Proxy*:

- Extends [*Monolith*](Part_2_Basic_Metapatterns/Monolith.md#monolith) or [*Layers*](Part_2_Basic_Metapatterns/Layers.md#layers) \(forming *Layers*\), [*Shards*](Part_2_Basic_Metapatterns/Shards.md#shards), or [*Services*](Part_2_Basic_Metapatterns/Services.md#services)\.
- Can be extended by another *Proxy* or merged with an [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) into an [*API Gateway*](Part_3_Extension_Metapatterns/Combined_Component.md#api-gateway)\.
- At least one *Proxy* per [*service*](Part_2_Basic_Metapatterns/Services.md#services) is employed by [*Message Bus*](Part_3_Extension_Metapatterns/Combined_Component.md#message-bus), [*Enterprise Service Bus*](Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb), [*Service Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#service-mesh), and [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\.
- Is a special case \(when there is a single kind of client\) of [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.


</details>
### Variants by transparency

A *Proxy* [may either fully isolate the system it represents or merely help establish connections](https://community.f5.com/kb/technicalarticles/what-is-a-proxy/282718) between clients and servers\. This resembles [closed and open layers](Part_2_Basic_Metapatterns/Layers.md#dependencies) because a *Proxy* is a [layer](Part_2_Basic_Metapatterns/Layers.md#layers) between a system and its clients\.

<details>
<summary>

#### Full Proxy
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Full Proxy.png" alt="Full Proxy" width=94% align="middle"/>

A *Full Proxy* processes every message between the system and its clients\. It completely isolates the system and may meddle with the protocols but it is resource\-heavy and adds to latency\. [*Adapters*](#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) and [*Response Caches*](#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache) are always *Full Proxies*\.

</details>
<details>
<summary>

#### Half\-Proxy
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Half Proxy.png" alt="Half Proxy" width=97% align="middle"/>

A *Half\-Proxy* intercepts, analyzes, and routes the session establishment request from a client but then goes out of the loop\. It may still forward the subsequent messages without looking into their content or it may even help connect the client and server directly, which is known as [*direct server return](https://www.haproxy.com/glossary/what-is-direct-server-return-dsr) \(DSR\)*\. This approach is faster and much less resource\-hungry but is also less secure and less flexible than that of *Full Proxy*\. A [*Firewall*](#firewall-api-rate-limiter-api-throttling), [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), or [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) may act as a *Half\-Proxy*\. IP telephony servers often use *DSR*: the server helps call parties find each other and establish direct media communication\.

</details>
### Variants by placement

As a *Proxy* stands between a \(sub\)system and its client\(s\), we can imagine a few ways to deploy it:

<details>
<summary>

#### Separate deployment: Standalone
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Proxy placement - Standalone.png" alt="Proxy placement - Standalone" width=96% align="middle"/>

We can deploy a *Proxy* as a separate system component\. This has the downside of an extra network hop \(higher latency\) in the way of every client’s request to the system and back but that is unavoidable in the following cases:

- The *Proxy* uses a lot of system resources, thus it cannot be colocated with another component\. This mostly affects [*Firewall*](#firewall-api-rate-limiter-api-throttling) and [*Cache*](#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache)\.
- The *Proxy* is stateful and deals with multiple services, which is true for a [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), or [*API Gateway*](#api-gateway)\.


</details>
<details>
<summary>

#### On the system side: Sidecar
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Proxy placement - Sidecar.png" alt="Proxy placement - Sidecar" width=100% align="middle"/>

We can often co\-locate a *Proxy* with our system when the latter is not distributed\. That avoids the extra network delay, traffic, operational complexity and does not add any new hardware which can fail at the most untimely moments\. Such a placement is called *Sidecar* \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] and it is mostly applicable to [*Adapters*](#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\.

It should be noted that *Sidecar* – co\-locating a generic component and business logic – is more of a DevOps approach than an architectural pattern, thus we can see it used in a variety of ways \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]:

- As a *Proxy* between a component and its clients\.
- As an extra [*service*](Part_2_Basic_Metapatterns/Services.md#services) that provides observability or configures the main service\.
- As a [*layer*](Part_2_Basic_Metapatterns/Layers.md#layers) with general\-purpose utilities\.
- As an *Adapter* for [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Sidecars.png" alt="Sidecars" width=100% align="middle"/>

[*Service Mesh*](Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) \([*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) for [*Microservices*](Part_2_Basic_Metapatterns/Services.md#microservices)\) makes heavy use of *Sidecars*\.

</details>
<details>
<summary>

#### On the client side: Ambassador
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Proxy placement - Ambassador.png" alt="Proxy placement - Ambassador" width=100% align="middle"/>

Finally, a *Proxy* may be co\-located with a component’s clients, making it an *Ambassador*  \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\. Its use cases include:

- Low\-latency systems with [stateful *shards*](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) – each client should access the shard that has their data, which the *Proxy* knows how to choose\.
- [*Adapters*](#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) that help client applications use an optimized or secure protocol\.


</details>
### Variants by function

*Proxies* are ubiquitous in backend systems as using one or several of them frees the underlying code from the need to provide boilerplate non\-business\-logic functionality\. It is common to have several kinds of *Proxies* deployed sequentially \(e\.g\. [*API Gateways*](#api-gateway) behind [*Load Balancers*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) behind a [*Firewall*](#firewall-api-rate-limiter-api-throttling)\) with many of them [*pooled*](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) to improve performance and stability\. It is also possible to employ multiple kinds of *Proxies*, each serving its own kind of client, in parallel, resulting in [*Backends for Frontends*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\.

As *Proxies* are used for many purposes, there are a variety of their specializations and names\. Below is a very rough categorization, complicated by the fact that real\-world *Proxies* often implement several categories at once\.

> For example, NGINX claims to be: an HTTP web server, [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), content [*Cache*](#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache), [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), TCP/UDP *Proxy* server, and mail *Proxy* server – all at once\.

<details>
<summary>

#### Firewall, \(API\) Rate Limiter, API Throttling
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Firewall.png" alt="Firewall" width=92% align="middle"/>

The *Firewall* is a component for white\- and black\-listing network traffic, mostly to protect against attacks\. It is possible to use both generic hardware *Firewalls* on the external perimeter for brute force \(D\)DoS protection and more complex access rules at a second layer of software *Firewalls* to protect critical data and services from unauthorized access\.

[*Rate Limiting*](https://testfully.io/blog/api-rate-limit/) makes sure that no single client uses too much of the system’s resources – it sets a limit on how many requests from a single source the system can process over a unit of time\. Any requests over the limit are rejected\.

*Throttling* differs from *Rate Limiting* in that over\-the\-limit requests are queued for later processing, effectively slowing down communication with aggressive clients\.

</details>
<details>
<summary>

#### Response Cache, Read\-Through Cache, Write\-Through Cache, Write\-Behind Cache, Cache, Caching Layer, Distributed Cache, Replicated Cache
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Cache.png" alt="Cache" width=100% align="middle"/>

If a system often gets identical requests, it is possible to remember its responses to most frequent of them and return the cached response without fully re\-processing the request\. The real thing is more complicated because users tend to change the data which the system stores, necessitating a variety of *cache refresh policies*\. A *Response Cache* may be co\-located with a *Load Balancer* or it may be \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] [*sharded*](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) \(each *Cache* processes a unique subset of requests\) and/or [*replicated*](Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) \(all the *Caches* are similar\) and thus require a *Load Balancer* of its own\.

It is called *Response Cache* because it stores the system’s responses to requests of its users or just *Cache* \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] because it is the most common kind of *Cache* in system architecture\.

If the cached subsystem is a database, we can discern between read and write requests:

- [*Read\-Through Cache*](https://www.enjoyalgorithms.com/blog/read-through-caching-strategy) is when the *Cache* is updated on a miss for a read request but is transparent to or invalidated by write requests\.
- [*Write\-Through Cache*](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy) is when the *Cache* is updated by write requests that pass through it\.
- [*Write\-Behind*](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern) is when the *Cache* aggregates multiple write requests to later send them to the database as a batch, saving bandwidth and possibly merging multiple updates of the same key\.


It is possible to combine multiple servers into a virtual *Caching Layer* \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]:

- In the simplest case, which does not require any additional instrumentation aside from a [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), the instances of the *Caches* are independent and may return stale results\.
- In a *Distributed Cache*, driven by a [*Sharding Proxy*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), every server \([*shard*](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition)\) holds a subset of the cached data, thus allowing for caching datasets which don’t fit in a single computer’s memory\.
- In a *Replicated Cache* the datasets of all the servers are identical and synchronized on any modification\. This scales the cache’s throughput but requires a kind of synchronization engine, like a [*Data Grid*](Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)\.


</details>
<details>
<summary>

#### Load Balancer, Sharding Proxy, Cell Router, Messaging Grid, Scheduler
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Load Balancer.png" alt="Load Balancer" width=100% align="middle"/>

Here we have a hardware or software component which distributes user traffic among multiple [instances](Part_2_Basic_Metapatterns/Shards.md#shards) of a service:

- A *Sharding Proxy* \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] selects a [*shard*](Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) based on specific data which is present in a request \(OSI level 7 request routing\) for a system where each shard owns a part of the system’s state, therefore only one \(or a few for [*replicated](Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) shards*\) of the shards has the data required to process the client’s request\.
- A [*Load Balancer*](https://en.wikipedia.org/wiki/Load_balancing_(computing)) \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] for a [*Pool of stateless instances*](Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) or [*Replicas*](Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica), or a *Messaging Grid* \[[FSA](Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] of [*Space\-Based Architecture*](Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture) evenly distributes the incoming traffic over identical request processors \([OSI level](https://en.wikipedia.org/wiki/OSI_model) 4 load balancing\) to protect any instance of the underlying system from overload\. In some cases it needs to be session\-aware \(process OSI level 7\) to assure that all the requests from a client are forwarded to the same instance of the service \[[DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\.
- It may forward read requests to [*Read\-Only Replicas*](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#readonly-replica) of the data while write requests are sent to the *master* database \([*CQRS*](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)\-like behavior\)\.
- A [*Cell Router*](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/cell-routing.html) chooses a data center which is the closest to the user’s location\.


*Load Balancers* are very common in high\-load backends\. High\-availability systems deploy multiple instances of a *Load Balancer* in parallel to remain functional if one of the *Load Balancers* fails\. CPU\-intensive applications \(like 3D games\) often post asynchronous tasks for execution by *Thread Pools* under the supervision of a *Scheduler*\. A similar pattern is found in OS kernels and *fiber* or *actor* frameworks where a limited set of CPU\-affined threads is scheduled to run a much larger number of tasks\.

</details>
<details>
<summary>

#### Dispatcher, Reverse Proxy, Ingress Controller, Edge Service, Microgateway
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Dispatcher.png" alt="Dispatcher" width=100% align="middle"/>

The [*Reverse Proxy*, *Ingress Controller*](https://traefik.io/blog/reverse-proxy-vs-ingress-controller-vs-api-gateway/), [*Edge Service*](https://medium.com/knerd/api-infrastructure-at-knewton-whats-in-an-edge-service-51a3777aeb41), or [*Microgateway*](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) is a router that stands between the Internet and the organization’s internal network\. It allows clients to use a public address for the system without knowing how and where their requests are processed\. It parses user requests and forwards them to an internal server based on the requests’ body\. A *Reverse Proxy* can be extended with a *firewall*, *SSL termination*, *load balancing*, and *caching* functionality\. Examples include Nginx\.

*Dispatcher* \[[POSA1](Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] is a similar component for a single\-process application\. It serves a complex command line interface by receiving and preprocessing user commands only to forward each command to a module which knows how to handle it\. The modules may register their commands with the *Dispatcher* at startup or there may be a static dispatch table in the code\.

You could have noticed that *Dispatcher* or *Reverse Proxy* is quite similar to *Load Balancer* or *Sharding Proxy* – they differ mostly in what kind of system lies below them: [*Services*](Part_2_Basic_Metapatterns/Services.md#services) or [*Shards*](Part_2_Basic_Metapatterns/Shards.md#shards)\.

</details>
<details>
<summary>

#### Adapter, Anticorruption Layer, Open Host Service, Gateway, Message Translator, API Service, Cell Gateway, \(inexact\) Backend for Frontend, Hardware Abstraction Layer \(HAL\), Operating System Abstraction Layer \(OSAL\), Platform Abstraction Layer \(PAL\), Database Abstraction Layer \(DBAL or DAL\), Database Access Layer, Data Mapper, Repository
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/Adapter.png" alt="Adapter" width=100% align="middle"/>

An *Adapter* \[[GoF](Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [DDS](Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] is a mostly stateless *Proxy* that translates between an internal and public protocol and API formats\. It may often be co\-located with a *Reverse Proxy*\. When it adapts messages, it is called a *Message Translator* \[[EIP](Part_7_Appendices/Appendix_B_Books_referenced_.md#deds), [POSA4](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\]\.

As an *Adapter* adapts in two directions, it is often found between two components \(in [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)\) or between a component and [*Middleware*](Part_3_Extension_Metapatterns/Middleware.md#middleware) \(in [*Enterprise Service Bus*](Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb) and [*Service Mesh*](Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh)\)\.

In \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\], when one component \(*consumer*\) depends on another \(*supplier*\), there may be an *Adapter* in between to decouple them\. It is called *Anticorruption Layer* \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] when owned by the *consumer*’s team or *Open Host Service* \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] if the *supplier* adds it to grant one or more stable interfaces \(*Published Languages* \[[DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\)\.

A *Gateway* \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] or [*API Service*](https://backendless.com/what-is-api-as-a-service/) often implies an *Adapter* with extra functionality, like *Reverse Proxy*, authorization and authentication\. [*Cell Gateway*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) is a *Gateway* for a [*Cell*](Part_2_Basic_Metapatterns/Services.md#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\.

When a *Gateway* translates a single public API method into several calls towards internal services, it becomes an *API Gateway* \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] which is an aggregate of *Proxy* \(for protocol translation\) and [*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.

An *Adapter* between an end\-user client \(web interface, mobile application, etc\.\) and the system’s API is often called [*Backend for Frontend*](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)\. It decouples the UI from the backend\-owned system’s API, giving the teams behind both components freedom to work with less synchronization\.

There is also a whole bunch of *Adapters* that aim to protect the business logic from its environment, the idea which is perfected by [*Hexagonal Architecture*](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture):

- [*Hardware Abstraction Layer*](https://en.wikipedia.org/wiki/Hardware_abstraction) \(*HAL*\) hides details of hardware to make the code portable\.
- [*Operating System Abstraction Layer*](https://en.wikipedia.org/wiki/Operating_system_abstraction_layer) \(*OSAL*\) or *Platform Abstraction Layer* \(*PAL*\) abstracts the OS to make the application cross\-platform\.
- [*Database Abstraction Layer*](https://en.wikipedia.org/wiki/Database_abstraction_layer) \(*DBAL* or *DAL*\), *Database Access Layer* \[[POSA4](Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] or *Data Mapper* \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] attempts to help building database\-agnostic applications by making all the databases look the same\.
- [*Repository*](https://martinfowler.com/eaaCatalog/repository.html) \[[PEAA](Part_7_Appendices/Appendix_B_Books_referenced_.md#mp), [DDD](Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] provides methods to access a record stored in a database as if it were an object in the application’s memory\.


> An *Adapter* creates a [layer of indirection](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) between your code and a library or service which it uses\. If the external component’s interface changes, or you need to substitute the thing with an incompatible implementation from another vendor, and your code accesses the component directly, you will have to make many changes throughout your code\. However, if there is an *Adapter* in\-between, your code depends only on the interface of the *Adapter*\. And when the external component changes or is replaced, only the relatively small *Adapter*’s implementation needs to change while your main code is blessed with ignorance of what lies beyond the *Adapter*’s borders\. 

</details>
<details>
<summary>

#### API Gateway
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/2/API Gateway.png" alt="API Gateway" width=100% align="middle"/>

*API Gateway* \[[MP](Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] is a fusion of [*Gateway*](#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(*Proxy*\) and [*API Composer*](Part_3_Extension_Metapatterns/Orchestrator.md#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) \([*Orchestrator*](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\)\. The *Gateway* aspect encapsulates the external \(public\) protocol while the *API Compose*r translates the system’s high\-level public API methods into multiple \(usually parallel\) calls to the APIs of internal components, collects the results and conjoins them into a response\.

*API Gateway* is [discussed in more detail](Part_3_Extension_Metapatterns/Orchestrator.md#api-gateway) under *Orchestrator*\.

</details>
### Evolutions

It usually makes little sense to get rid of a *Proxy* once it has been integrated into a system\. The only real drawback to using a *Proxy* is a slight increase in latency for user requests which may be mitigated through the creation of [bypass channels](#halfproxy) between the clients and a service that needs low latency\. The other drawback of the pattern, the *Proxy* being a single point of failure, is countered by deploying multiple instances of the *Proxy*\.

As *Proxies* are usually third\-party products, there is not much we can change about them:

- We can add another kind of a *Proxy* on top of an existing one\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Proxy add Proxy.png" alt="Proxy add Proxy" width=100% align="middle"/>

- We can use a stack of *Proxies* per client, making *Backends for Frontends*\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/2/Proxy to Backends for Frontends.png" alt="Proxy to Backends for Frontends" width=100% align="middle"/>

### Summary

 A *Proxy* represents your system to its clients and takes care of some aspects of the communication\. It is common to see multiple *Proxies* deployed sequentially as they are often stackable\.

