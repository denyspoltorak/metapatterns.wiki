<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Plugins.png" alt="Plugins" loading="lazy" width=100%/>
</a>
</div>

*Overspecialize, and you breed in weakness\.* Customize the system through attachable modules\.

<ins>Known as:</ins> Plug\-In Architecture \[[FSA](<Books referenced#fsa>)\], \(misapplied\) Microkernel \(Architecture\) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\], Plugin \[[PEAA](<Books referenced#peaa>)\], Addons, Add\-ins, Extensions, [Strategy](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>), [POSA4](<Books referenced#posa4>)\], Reflection \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\], Aspects, Hooks\.

<ins>Variants:</ins> [*Hexagonal Architecture*](<Hexagonal Architecture>) and [*Microkernel*](<Microkernel>) got dedicated chapters\. Plugins have many variations\.

<ins>Structure:</ins> A [*Monolith*](<Monolith>) extended with one or more modules that customize its behavior\.

<ins>Type:</ins> Implementation, extension\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Some aspects are easy to customize | Testability is poor \(too many combinations\) |
| The customized system is relatively light\-weight | Performance is suboptimal |
| Platform\-specific optimizations are supported | Designing good plugin APIs is hard |
| The custom pieces may be written in a different programming language or DSL |  |

<ins>References:</ins> \[[SAP](<Books referenced#sap>)\] and \[[FSA](<Books referenced#fsa>)\] [mistakenly](<Ambiguous patterns#microkernel>) call this pattern *Microkernel* and dedicate chapters to it\.

Most systems require some extent of customizability all the way from the basic codec selection by a video player to the screens full of tools and wizards unlocked once you upgrade your subscription plan\. This is achieved by keeping the *core* functionality separate from its extensions, which are developed by either your team or external enthusiasts to modify behavior of the system\. The cost of flexibility is paid in complexity of design – the need to predict which aspects should be customizable and which APIs are good for known \(and unknown\) uses by the extensions\. Heavy communication between the core and *plugins* negatively impacts performance\.

### Performance

Using plugins usually degrades performance\. The effect may be negligible for in\-process plugins \(such as strategies or codecs\) but it becomes noticeable if inter\-process communication or networking is involved\.

The only case for a plugin to improve performance of a system that I can think up is when a part of the client’s business logic moves to a plugin of a lower layer of a system\. That is similar to the [strategy injection optimization for *Layers*](<Layers#performance>)\. Real\-world examples include:

- The use of *stored procedures* in databases,
- HFT rules and price tables [uploaded](https://www.youtube.com/watch?v=sX2nF1fW7kI) to a network card or FPGA,
- Customization of supplier services for varying needs of their client services in [*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Plugins-injection.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Plugins-injection.png" alt="Plugins-injection" loading="lazy" width=100%/>
</a>
</div>

### Dependencies

Each *plugin* depends on the *core*’s *API* \(for *Addons*\) or *SPI* \(for *Plugins*\) for the functionality it extends\. That makes the APIs and SPIs nearly impossible to modify, only to extend, as there tend to be many plugins in the field, some of them out of active development, that rely on any given method of the already published interfaces\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Plugins.png" alt="Plugins" loading="lazy" width=100%/>
</a>
</div>

### Applicability

*Plugins* are <ins>good</ins> for:

- *Product lines\.* The shared *core* functionality and some *plugins* are reused by many flavors of the product\. Per\-client customizations are largely built using existing plugins\.
- *Frameworks\.* A framework is a functional core to be customized by its users\. When shipped with a set of plugins it becomes ready\-to\-use\.
- *Platform\-specific customizations\. Plugins* allow both for native look and feel \(e\.g\. desktop vs mobile vs console\) and for the use of platform\-specific hardware\.


*Plugins* <ins>do not perform well</ins> in:

- *Highly optimized applications\.* Any generic code tends to be inefficient\. A generic API that serves a family of plugins is unlikely to be optimized for the use by any one of them\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Plugins.png" alt="Plugins" loading="lazy" width=68%/>
</a>
</div>

*Plugins*:

- Implement [*Monolith*](<Monolith>) or sometimes [*Layers*](<Layers>)\.
- Extend [*Monolith*](<Monolith>) or [*Layers*](<Layers>) with one or two layers of services\.


## Variants

*Plugins* are highly variable and omnipresent if we take [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] for a kind of plugin:

### By integration

The terminology is not settled, but according to what I found over the Web:

- A *Plugin* is registered with and called by the system’s *core* to add or extend a specific functionality\. It is usually made by a third party\.
- An *Add\-in* is even more deeply integrated – the system has been designed to provide it thorough access to its internals\. It comes from the system’s creators\.
- An *Extension* changes use cases by modifying the application’s business logic, but it is still called by the application’s *core*\.
- An *Addon* is built on top of the system’s API and calls into the system from outside – it is more like an external [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository>) or [*Orchestrator*](<Orchestrator>) for the system\.


### By abstractness

A system may use plugins that are more abstract than the core, less abstract or both:

- High\-level plugins tend to be related to user experience, statistics, or metadata\. They use the core in their own business logic\. *Addons* belong here\.
- Low\-level plugins encapsulate algorithms that are used by the core’s business logic\.
- Some customizations require multiple plugins: a high\-level user\-facing addon may rely on algorithms or pieces of business logic implemented by several complementary low\-level plugins\.


### By the direction of communication

A plugin may:

- Provide input to the core \(as UI screens and [CLI](https://en.wikipedia.org/wiki/Command-line_interface) connections\)\.
- Receive output from the core \(e\.g\. collection of statistics\)\.
- Participate in both input and output \(like health check instrumentation\)\.
- Take the role of [*Controller*](<Orchestrator>) \(*Orchestrator*\) – the plugin processes events from the core and decides on the core’s further behavior\.
- Be a data processor – the plugin implements a part of a [data processing](<Four kinds of software#computational-single-run-user-input>) algorithm which is run by the core\. This enables platform\-specific optimizations, like SIMD or DSP\.


### By linkage

Plugins may be *built in* or selected dynamically:

- Every *flavor* \(e\.g\. free, lite, pro, premium\) of a product line incorporates a single set of plugins \(configuration\) built into the application\. Web services often use this kind of customization for [*Multitenancy*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>)\.
- Other systems choose and initiate their plugins on startup according to their configuration files or licenses\.
- Still others support attaching and detaching plugins dynamically at runtime\.


### By granularity

Plugins come in different sizes:

- Small functions or classes are built into the core\. They seem to implement the [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] / *Plugins* \[[PEAA](<Books referenced#peaa>)\] design patterns\.
- [*Aspects*](https://en.wikipedia.org/wiki/Aspect_(computer_programming)), such as logging and memory management, pervade a system and are accessed from many places in its code\. *Reflection* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] probably belongs there\.
- Modules are plugged in as separate system components\. This kind of *Plugins* matches the topic of this book and is further developed by [*Hexagonal Architecture*](<Hexagonal Architecture>) and [*Microkernel*](<Microkernel>)\.


### By the number of instances

A plugin may be:

- *Mandatory* \(1 instance\), like a piece of algorithm used by the core for a calculation\.
- *Optional* \(0 or 1 instance\), like a smart coloring scheme for a text editor\.
- *Subscriptional* \(0 or more instances\), like log output which may go to a console, the system log, a log file or socket in any combination, or to all of them at once\.


### By execution mode

Plugins may be:

- Linked as a binary code called from within the core\.
- Written in a [*domain\-specific language*](https://en.wikipedia.org/wiki/Domain-specific_language) \(*DSL*\) and [interpreted](<Microkernel#interpreter-script-domain-specific-language-dsl>) by the core\.
- Remote, available as a stand\-alone web service or even hardware component which the core needs to access through a dedicated protocol\.


## Summary

*Plugins* allow for customization of a component’s behavior at the cost of increased complexity, poor testability and somewhat reduced performance\.

| \<\< [Implementation metapatterns](<Implementation metapatterns>) | ^ [Implementation metapatterns](<Implementation metapatterns>) ^ | [Hexagonal Architecture](<Hexagonal Architecture>) \>\> |
| --- | --- | --- |