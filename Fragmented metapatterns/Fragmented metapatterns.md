There are several [topologies](<System topologies>) with no system\-wide layers\. Some of them incorporate two or three orthogonal domains which vary in abstractness to the extent that a service \(limited to a subdomain\) of one domain acts as a layer for another domain\.

### [Layered Services](<Layered Services>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layered%20Services.png" alt="A diagram of Layered Services, with explanations." loading="lazy" width=100%/>
</a>
</div>

[*Layered Services*](<Layered Services>) is an umbrella metapattern which highlights implementation details of [*Services*](<Services>), [*Pipeline*](<Pipeline>), or [*Monolith*](<Monolith>)\.

*<ins>Includes</ins>*: Orchestrated Three\-Layered Services, Choreographed Two\-Layered Services, and Command Query Responsibility Segregation \(CQRS\)\.

### [Polyglot Persistence](<Polyglot Persistence>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png" alt="A diagram of Services with Polyglot Persistence, with explanations." loading="lazy" width=100%/>
</a>
</div>

[*Polyglot Persistence*](<Polyglot Persistence>) is about using multiple data stores which differ in roles or technologies\. Each of the upper\-level components may have access to any data store\. Each data store is a [*Shared Repository*](<Shared Repository>)\.

*<ins>Includes</ins>*: specialized data stores, private and shared databases, data file, and Content Delivery Network \(CDN\); read\-only replicas, Reporting Database, CQRS View Database, Memory Image, Query Service, search index, historical data, and Cache\-Aside\.

### [Backends for Frontends](<Backends for Frontends (BFF)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png" alt="A diagram of Services with Backends for Frontends, with explanations." loading="lazy" width=100%/>
</a>
</div>

[*Backends for Frontends*](<Backends for Frontends (BFF)>) feature a service \(*BFF*\) for each kind of the system’s client\. A *BFF* may be a [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), or both\. Each *BFF* communicates with all the components below it\. The pattern looks like multiple *Proxies* or *Orchestrators* deployed in parallel\.

*<ins>Includes</ins>*: Layered Microservice Architecture\.

### [Service\-Oriented Architecture](<Service-Oriented Architecture (SOA)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png" alt="A diagram of Service-Oriented Architecture, with explanations." loading="lazy" width=100%/>
</a>
</div>

[*SOA*](<Service-Oriented Architecture (SOA)>) comprises three or four layers of services, with each layer making a domain\. The upper layer contains [*Orchestrators*](<Orchestrator>) which are often client\-specific, just like [*BFF*](<Backends for Frontends (BFF)>)*s*\. The second layer incorporates business rules and is divided into business subdomains\. The lower layer\(s\) are libraries and utilities, grouped by functionality and technologies\. Any component may use \(orchestrate\) anything below it\.

*<ins>Includes</ins>*: distributed monolith, enterprise SOA, and Domain\-Oriented Microservice Architecture \(DOMA\)\.

### [Hierarchy](<Hierarchy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="A diagram of Hierarchy, with explanations." loading="lazy" width=100%/>
</a>
</div>

Some domains allow for [hierarchical composition](<Hierarchy>) where the functionality is spread over a tree of components\.

*<ins>Includes</ins>*: Orchestrator of Orchestrators, Presentation\-Abstraction\-Control \(PAC\) and Hierarchical Model\-View\-Controller \(HMVC\), Bus of Buses, and the WSO2 version of Cell\-Based \(Microservice\) Architecture \(Services of Services\)\.

| \<\< [Sandwich](<Sandwich>) | ^ [Home](<Home>) ^ | [Layered Services](<Layered Services>) \>\> |
| --- | --- | --- |