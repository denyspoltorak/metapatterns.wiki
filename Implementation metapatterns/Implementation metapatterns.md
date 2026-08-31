A few architectures focus on implementation of components:

### [Plugins](<Plugins>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Plugin Architecture." loading="lazy" width=100%/>
</a>
</div>

The [*Plugins*](<Plugins>) family of patterns is about separating a system’s main logic from the customizable details of its behavior\. That allows for the same codebase to be used for multiple flavors or customers\.

*<ins>Includes</ins>*: Plug\-In Architecture, Addons, Addins, Strategy, Hooks\.

### [Hexagonal Architecture](<Hexagonal Architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png" alt="Hexagonal Architecture." loading="lazy" width=100%/>
</a>
</div>

[*Hexagonal Architecture*](<Hexagonal Architecture>) is a specialization of [*Plugins*](<Plugins>) where every external dependency is isolated behind an [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), making it easy to update or replace third\-party components\.

*<ins>Includes</ins>*: Ports and Adapters, Onion Architecture, and Clean Architecture; Model\-View\-Presenter \(MVP\), Model\-View\-ViewModel \(MVVM\), Model\-View\-Controller \(MVC\), and Action\-Domain\-Responder \(ADR\); Pedestal and Cell \(Cluster or Domain\)\.

### [Microkernel](<Microkernel>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Microkernel." loading="lazy" width=100%/>
</a>
</div>

[*Microkernel*](<Microkernel>) is another derivation of [*Plugins*](<Plugins>), featuring a rudimentary *core* component which mediates between resource *consumers* \(*applications*\) and resource *providers*\. The *microkernel* is a [*Middleware*](<Middleware>) to the *applications* and an [*Orchestrator*](<Orchestrator>) to the *providers*\.

*<ins>Includes</ins>*: operating system, software framework, virtualizer, distributed runtime, interpreter, configuration file, Saga Engine, and AUTOSAR Classic Platform\.

### [Mesh](<Mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Services communicating through a mesh." loading="lazy" width=100%/>
</a>
</div>

A [*Mesh*](<Mesh>) consists of intercommunicating shards, each of which may host an application\. The shards coalesce into a fault\-tolerant distributed [*Middleware*](<Middleware>)\.

*<ins>Includes</ins>*: peer\-to\-peer networks, Leaf\-Spine Architecture, Actors, Service Mesh, and Space\-Based Architecture\.

| \<\< [Hierarchy](<Hierarchy>) | ^ [Home](<Home>) ^ | [Plugins](<Plugins>) \>\> |
| --- | --- | --- |