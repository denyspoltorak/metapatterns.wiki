# Part 5\. Implementation Metapatterns

There are patterns that describe implementation of components:

<details>
<summary>#### [Plugins](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Plugins" width=100% align="middle"/>

The _Plugins_ pattern is about separating a system’s main logic from the customizable details of its behavior\. That allows for the same codebase to be used for multiple flavors or customers\.

_<ins>Includes</ins>_: Plug\-In Architecture, Addons, Strategy, Hooks\.

</details>
<details>
<summary>#### [Hexagonal Architecture](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=100% align="middle"/>

_Hexagonal Architecture_ is a specialization of _Plugins_ where every external dependency is isolated behind an _Adapter_, making it easy to update or replace third\-party components\.

_<ins>Includes</ins>_: Ports and Adapters, Onion Architecture, Clean Architecture; Model\-View\-Presenter \(MVP\), Model\-View\-ViewModel \(MVVM\), Model\-View\-Controller \(MVC\), and Action\-Domain\-Responder \(ADR\)\.

</details>
<details>
<summary>#### [Microkernel](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

This is another derivation of _Plugins_, with a rudimentary _core_ component which mediates between resource consumers \(_applications_\) and resource _providers_\. The _Microkernel_ is a _Middleware_ to the _applications_ and an _Orchestrator_ to the _providers_\.

_<ins>Includes</ins>_: operating system, software framework, virtualizer, distributed runtime, interpreter, configuration file, Saga Engine, AUTOSAR Classic Platform\.

</details>
<details>
<summary>#### [Mesh](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Mesh" width=100% align="middle"/>

A _Mesh_ consists of intercommunicating shards, each of which may host an application\. The shards coalesce into a fault\-tolerant distributed _Middleware_\.

_<ins>Includes</ins>_: grid; peer\-to\-peer networks, Leaf\-Spine Architecture, Actors, Service Mesh, Space\-Based Architecture\.

</details>
