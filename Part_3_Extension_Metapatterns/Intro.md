# Part 3\. Extension Metapatterns

These patterns extend *Services*, *Shards*, or even a *Monolith* with a layer that provides an aspect or two of the system’s behavior and often glues other components together\.

<details>
<summary>

#### [Middleware](Part_3_Extension_Metapatterns/Middleware.md#middleware)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Middleware.png" alt="Middleware" width=100% align="middle"/>

*Middleware* is a layer that implements communication between instances of the system’s components and it may also manage the instances\. This way each instance is relieved of the need to track the other instances which it accesses\.

*<ins>Includes</ins>*: \(Message\) Broker and Deployment Manager\.

</details>
<details>
<summary>

#### [Shared Repository](Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Shared Repository.png" alt="Shared Repository" width=100% align="middle"/>

A *Shared Repository* stores the system’s data, maintains its integrity through transactions, and may support subscriptions to changes in subsets of the data\. That lets other system components concentrate on implementing the business logic\.

*<ins>Includes</ins>*: Shared Database, Blackboard, Data Grid of Space\-Based Architecture, Shared Memory, and Shared File System\.

</details>
<details>
<summary>

#### [Proxy](Part_3_Extension_Metapatterns/Proxy.md#proxy)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Proxy.png" alt="Proxy" width=100% align="middle"/>

A *Proxy* mediates between a system and its clients, transparently taking care of some generic functionality\.

*<ins>Includes</ins>*: Full Proxy and Half\-Proxy; Sidecar and Ambassador; Firewall, Response Cache, Load Balancer, Reverse Proxy and various Adapters, e\.g\. Anticorruption Layer, Open Host Service, XXX Abstraction Layers and Repository\.

</details>
<details>
<summary>

#### [Orchestrator](Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

An *Orchestrator* implements use cases as sequences of calls to the underlying components which are usually left unaware of each other’s existence\.

*<ins>Includes</ins>*: Workflow Owner, Application Layer, Facade, Mediator; API Composer, Scatter\-Gather, MapReduce, Process Manager, Saga Execution Component, and Integration \(Micro\-\)Service\.

</details>
<details>
<summary>

#### [Combined Component](Part_3_Extension_Metapatterns/Combined_Component.md#combined-component)
</summary>

Several patterns combine the functionality of two or more extension layers\.

*<ins>Includes</ins>*: Message Bus, API Gateway, Event Mediator, Enterprise Service Bus, Service Mesh, Middleware of Space\-Based Architecture, and Shared Event Store\.

</details>
