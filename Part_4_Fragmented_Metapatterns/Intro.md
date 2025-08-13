# Part 4\. Fragmented Metapatterns

There are several patterns with no system\-wide layers\. Some of them incorporate two or three orthogonal domains which vary in abstractness to the extent that a service \(limited to a subdomain\) of one domain acts as a layer for another domain\.

<details>
<summary>#### [Layered Services](../Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Layered Services.png" alt="Layered Services" width=100% align="middle"/>

_Layered Services_ is an umbrella metapattern that highlights implementation details of _Services_, _Pipeline_, or _Monolith_\.

_<ins>Includes</ins>_: Orchestrated Three\-Layered Services, Choreographed Two\-Layered Services, Command Query Responsibility Segregation \(CQRS\)\.

</details>
<details>
<summary>#### [Polyglot Persistence](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Polyglot Persistence.png" alt="Polyglot Persistence" width=100% align="middle"/>

_Polyglot Persistence_ is about using multiple data stores which differ in roles or technologies\. Each of the upper\-level components may have access to any data store\. Each data store is a _Shared Repository_\.

_<ins>Includes</ins>_: specialized databases, private and shared databases, data file, Content Delivery Network \(CDN\); read\-only replica, Reporting Database, CQRS View Database, Memory Image, Query Service, search index, historical data, Cache\-Aside\.

</details>
<details>
<summary>#### [Backends for Frontends](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Backends for Frontends.png" alt="Backends for Frontends" width=100% align="middle"/>

_Backends for Frontends_ feature a service \(_BFF_\) for each kind of the system’s client\. A _BFF_ may be a _Proxy_, _Orchestrator_ or both\. Each _BFF_ communicates with all the components below it\. The pattern looks like multiple _Proxies_ or _Orchestrators_ deployed in parallel\.

_<ins>Includes</ins>_: Layered Microservice Architecture\.

</details>
<details>
<summary>#### [Service\-Oriented Architecture](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Service-Oriented Architecture.png" alt="Service-Oriented Architecture" width=100% align="middle"/>

_SOA_ comprises three or four layers of services, with each layer making a domain\. The upper layer contains _Orchestrators_ which are often client\-specific, just like _BFFs_\. The second layer incorporates business rules and is divided into business subdomains\. The lower layer\(s\) are libraries and utilities, grouped by functionality and technologies\. Any component may use \(orchestrate\) anything below it\.

_<ins>Includes</ins>_: Segmented Architecture; distributed monolith, enterprise SOA\.

</details>
<details>
<summary>#### [Hierarchy](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

Some domains allow for hierarchical composition where the functionality is spread throughout a tree of components\.

_<ins>Includes</ins>_: Orchestrator of Orchestrators, Presentation\-Abstraction\-Control \(PAC\) and Hierarchical Model\-View\-Controller \(HMVC\), Bus of Buses, and Cell\-Based \(Microservice\) Architecture \(WSO2 version\) \(Services of Services\)\.

</details>
