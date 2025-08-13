# Part 2\. Basic Metapatterns

Basic metapatterns are both common stand\-alone architectures and building blocks for more complex systems\. They include the single\-component _Monolithic_ architecture and the results of its division along each of the [coordinate axes](../Metapatterns.md#the-system-of-coordinates), namely _abstractness_, _subdomain_, and _sharding_:

<details>
<summary>#### [Monolith](../Part_2_Basic_Metapatterns/Monolith.md#monolith)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Monolith.png" alt="Monolith" width=100% align="middle"/>

_Monolith_ is a single\-component system, the simplest possible architecture\. It is easy to write but hard to evolve and maintain\.

_<ins>Includes</ins>_: Reactor, Proactor, and Half\-Sync/Half\-Async\.

</details>
<details>
<summary>#### [Shards](../Part_2_Basic_Metapatterns/Shards.md#shards)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Shards.png" alt="Shards" width=100% align="middle"/>

_Shards_ are multiple instances of a _Monolith_\. They are scalable but usually require an external component for coordination\.

_<ins>Includes</ins>_: Shards and Amazon Cells, Replicas, Pool of Stateless Instances, and Create on Demand\.

</details>
<details>
<summary>#### [Layers](../Part_2_Basic_Metapatterns/Layers.md#layers)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Layers.png" alt="Layers" width=100% align="middle"/>

_Layers_ contain one component per level of abstraction\. The layers may vary in technologies and forces and scale individually\.

_<ins>Includes</ins>_: Layers and Tiers\.

</details>
<details>
<summary>#### [Services](../Part_2_Basic_Metapatterns/Services.md#services)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Services.png" alt="Services" width=93% align="middle"/>

_Services_ divide a system into subdomains, often resulting in parts of comparable size assignable to dedicated teams\. However, a system of _Services_ is hard to synchronize or debug\.

_<ins>Includes</ins>_: Service\-Based Architecture, Modular Monolith \(Modulith\), Microservices, Device Drivers, and Actors\.

</details>
<details>
<summary>#### [Pipeline](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Pipeline.png" alt="Pipeline" width=100% align="middle"/>

A _Pipeline_ is a kind of _Services_ with unidirectional flow\. Each service implements a single step of data processing\. The system is flexible but may grow out of control\. 

_<ins>Includes</ins>_: Pipes and Filters, Choreographed Event\-Driven Architecture, and Data Mesh\.

</details>
