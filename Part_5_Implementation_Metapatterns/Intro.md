# Part 5\. Implementation Metapatterns

There are patterns that describe implementation of components:

<details>
<summary>

#### [Plugins](Part_5_Implementation_Metapatterns/Plugins.md#plugins)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Plugins" width=100% align="middle"/>

The *Plugins* pattern is about separating a system’s main logic from the customizable details of its behavior\. That allows for the same codebase to be used for multiple flavors or customers\.

*<ins>Includes</ins>*: Plug\-In Architecture, Addons, Strategy, Hooks\.

</details>
<details>
<summary>

#### [Hexagonal Architecture](Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=100% align="middle"/>

*Hexagonal Architecture* is a specialization of *Plugins* where every external dependency is isolated behind an *Adapter*, making it easy to update or replace third\-party components\.

*<ins>Includes</ins>*: Ports and Adapters, Onion Architecture, Clean Architecture; Model\-View\-Presenter \(MVP\), Model\-View\-ViewModel \(MVVM\), Model\-View\-Controller \(MVC\), and Action\-Domain\-Responder \(ADR\)\.

</details>
<details>
<summary>

#### [Microkernel](Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

This is another derivation of *Plugins*, with a rudimentary *core* component which mediates between resource consumers \(*applications*\) and resource *providers*\. The *Microkernel* is a *Middleware* to the *applications* and an *Orchestrator* to the *providers*\.

*<ins>Includes</ins>*: operating system, software framework, virtualizer, distributed runtime, interpreter, configuration file, Saga Engine, AUTOSAR Classic Platform\.

</details>
<details>
<summary>

#### [Mesh](Part_5_Implementation_Metapatterns/Mesh.md#mesh)
</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Mesh" width=100% align="middle"/>

A *Mesh* consists of intercommunicating shards, each of which may host an application\. The shards coalesce into a fault\-tolerant distributed *Middleware*\.

*<ins>Includes</ins>*: grid; peer\-to\-peer networks, Leaf\-Spine Architecture, Actors, Service Mesh, Space\-Based Architecture\.

</details>
