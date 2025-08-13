# Part 4\. Fragmented Metapatterns

There are several patterns with no system\-wide layers\. Some of them incorporate two or three orthogonal domains which vary in abstractness to the extent that a service \(limited to a subdomain\) of one domain acts as a layer for another domain\.

<details>
<summary>

#### [Layered Services](Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Layered Services.png" alt="Layered Services" width=100% align="middle"/>

*Layered Services* is an umbrella metapattern that highlights implementation details of *Services*, *Pipeline*, or *Monolith*\.

*<ins>Includes</ins>*: Orchestrated Three\-Layered Services, Choreographed Two\-Layered Services, Command Query Responsibility Segregation \(CQRS\)\.

</details>
<details>
<summary>

#### [Polyglot Persistence](Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Polyglot Persistence.png" alt="Polyglot Persistence" width=100% align="middle"/>

*Polyglot Persistence* is about using multiple data stores which differ in roles or technologies\. Each of the upper\-level components may have access to any data store\. Each data store is a *Shared Repository*\.

*<ins>Includes</ins>*: specialized databases, private and shared databases, data file, Content Delivery Network \(CDN\); read\-only replica, Reporting Database, CQRS View Database, Memory Image, Query Service, search index, historical data, Cache\-Aside\.

</details>
<details>
<summary>

#### [Backends for Frontends](Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Backends for Frontends.png" alt="Backends for Frontends" width=100% align="middle"/>

*Backends for Frontends* feature a service \(*BFF*\) for each kind of the system’s client\. A *BFF* may be a *Proxy*, *Orchestrator* or both\. Each *BFF* communicates with all the components below it\. The pattern looks like multiple *Proxies* or *Orchestrators* deployed in parallel\.

*<ins>Includes</ins>*: Layered Microservice Architecture\.

</details>
<details>
<summary>

#### [Service\-Oriented Architecture](Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Service-Oriented Architecture.png" alt="Service-Oriented Architecture" width=100% align="middle"/>

*SOA* comprises three or four layers of services, with each layer making a domain\. The upper layer contains *Orchestrators* which are often client\-specific, just like *BFFs*\. The second layer incorporates business rules and is divided into business subdomains\. The lower layer\(s\) are libraries and utilities, grouped by functionality and technologies\. Any component may use \(orchestrate\) anything below it\.

*<ins>Includes</ins>*: Segmented Architecture; distributed monolith, enterprise SOA\.

</details>
<details>
<summary>

#### [Hierarchy](Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

Some domains allow for hierarchical composition where the functionality is spread throughout a tree of components\.

*<ins>Includes</ins>*: Orchestrator of Orchestrators, Presentation\-Abstraction\-Control \(PAC\) and Hierarchical Model\-View\-Controller \(HMVC\), Bus of Buses, and Cell\-Based \(Microservice\) Architecture \(WSO2 version\) \(Services of Services\)\.

</details>
