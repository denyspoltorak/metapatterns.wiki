## Plugins

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Plugins.png" alt="Plugins" width=100% align="middle"/>

_Overspecialize, and you breed in weakness\._ Customize the system through attachable modules\.

<ins>Known as:</ins> Plug\-In Architecture \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], \(misapplied\) Microkernel \(Architecture\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], Plugin \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\], Addons, Strategy \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\], Reflection \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\], Aspects, Hooks\.

<ins>Variants:</ins> [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) and [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) got dedicated chapters\. Plugins have many variations\.

<ins>Structure:</ins> A [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) extended with one or more modules that customize its behavior\.

<ins>Type:</ins> Implementation, extension\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Some aspects are easy to customize | Testability is poor \(too many combinations\) |
| The customized system is relatively light\-weight | Performance is suboptimal |
| Platform\-specific optimizations are supported | Designing good plugin APIs is hard |
| The custom pieces may be written in a different programming language or DSL |  |


<ins>References:</ins> \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp)\] and \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] [mistakenly](../Part_6_Analytics/Ambiguous_patterns.md#microkernel) call this pattern _Microkernel_ and dedicate chapters to it\.

Most systems require some extent of customizability all the way from the basic codec selection by a video player to the screens full of tools and wizards unlocked once you upgrade your subscription plan\. This is achieved by keeping the _core_ functionality separate from its extensions, which are developed by either your team or external enthusiasts to modify behavior of the system\. The cost of flexibility is paid in complexity of design – the need to predict which aspects should be customizable and which APIs are good for known \(and unknown\) uses by the extensions\. Heavy communication between the core and _plugins_ negatively impacts performance\.

<details>
<summary>#### Performance</summary>

Using plugins usually degrades performance\. The effect may be negligible for in\-process plugins \(such as strategies or codecs\) but it becomes noticeable if inter\-process communication or networking is involved\.

The only case for a plugin to improve performance of a system that I can think up is when a part of the client’s business logic moves to a plugin of a lower layer of a system\. That is similar to the [strategy injection optimization for _Layers_](../Part_2_Basic_Metapatterns/Layers.md#performance)\. Real\-world examples include:

- The use of _stored procedures_ in databases,
- HFT rules and price tables [uploaded](https://www.youtube.com/watch?v=sX2nF1fW7kI) to a network card or FPGA,
- Customization of supplier services for varying needs of their client services in [_Domain\-Oriented Microservice Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#domainoriented-microservice-architecture-doma)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Plugins-injection.png" alt="Plugins-injection" width=100% align="middle"/>

</details>
<details>
<summary>#### Dependencies</summary>

Each _plugin_ depends on the _core_’s _API_ \(for _Addons_\) or _SPI_ \(for _Plugins_\) for the functionality it extends\. That makes the APIs and SPIs nearly impossible to modify, only to extend, as there tend to be many plugins in the field, some of them out of active development, that rely on any given method of the already published interfaces\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Plugins.png" alt="Plugins" width=100% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Plugins_ are <ins>good</ins> for:

- _Product lines\._ The shared _core_ functionality and some _plugins_ are reused by many flavors of the product\. Per\-client customizations are largely built using existing plugins\.
- _Frameworks\._ A framework is a functional core to be customized by its users\. When shipped with a set of plugins it becomes ready\-to\-use\.
- _Platform\-specific customizations\. Plugins_ allow both for native look and feel \(e\.g\. desktop vs mobile vs console\) and for the use of platform\-specific hardware\.


_Plugins_ <ins>do not perform well</ins> in:

- _Highly optimized applications\._ Any generic code tends to be inefficient\. A generic API that serves a family of plugins is unlikely to be optimized for the use by any one of them\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Plugins.png" alt="Plugins" width=68% align="middle"/>

_Plugins_:

- Implement [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or sometimes [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Extend [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) with one or two layers of services\.


</details>
### Variants

_Plugins_ are highly variable and omnipresent if we take _Strategy_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] for a kind of plugin:

<details>
<summary>#### By the direction of control</summary>

The terminology is not settled, but according to what I found over the Web:

- True _Plugins_ are registered with and called by the system’s _core_, they may call back into the core or return results – they are parts of the system\.
- _Addons_ are built on top of the system’s API and call into the system from outside – they are more like external [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) for the system\.


</details>
<details>
<summary>#### By abstractness</summary>

A system may use plugins that are more abstract than the core, less abstract or both:

- High\-level plugins tend to be related to user experience, statistics, or metadata\. They use the core in their own business logic\. _Addons_ belong here\.
- Low\-level plugins encapsulate algorithms that are used by the core’s business logic\.
- Some customizations require multiple plugins: a high\-level user\-facing addon may rely on algorithms or pieces of business logic implemented by several complementary low\-level plugins\.


</details>
<details>
<summary>#### By the direction of communication</summary>

A plugin may:

- Provide input to the core \(as UI screens and [CLI](https://en.wikipedia.org/wiki/Command-line_interface) connections\)\.
- Receive output from the core \(e\.g\. collection of statistics\)\.
- Participate in both input and output \(like health check instrumentation\)\.
- Take the role of [_Controller_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \(_Orchestrator_\) – the plugin processes events from the core and decides on the core’s further behavior\.
- Be a data processor – the plugin implements a part of a [data processing](../Part_1_Foundations/Four_kinds_of_software.md#computational-single-run-user-input) algorithm which is run by the core\. This enables platform\-specific optimizations, like SIMD or DSP\.


</details>
<details>
<summary>#### By linkage</summary>

Plugins may be _built in_ or selected dynamically:

- Every _flavor_ \(e\.g\. free, lite, pro, premium\) of a product line incorporates a single set of plugins \(configuration\) built into the application\.
- Other systems choose and initiate their plugins on startup according to their configuration files or licenses\.
- Still others support attaching and detaching plugins dynamically at runtime\.


</details>
<details>
<summary>#### By granularity</summary>

Plugins come in different sizes:

- Small functions or classes are built into the core\. They seem to implement the _Strategy_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] / _Plugins_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] design patterns\.
- [_Aspects_](https://en.wikipedia.org/wiki/Aspect_(computer_programming)), such as logging and memory management, pervade a system and are accessed from many places in its code\. _Reflection_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] probably belongs there\.
- Modules are plugged in as separate system components\. This kind of _Plugins_ matches the topic of this book and is further developed by [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) and [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\.


</details>
<details>
<summary>#### By the number of instances</summary>

A plugin may be:

- _Mandatory_ \(1 instance\), like a piece of algorithm used by the core for a calculation\.
- _Optional_ \(0 or 1 instance\), like a smart coloring scheme for a text editor\.
- _Subscriptional_ \(0 or more instances\), like log output which may go to a console, the system log, a log file or socket in any combination, or to all of them at once\.


</details>
<details>
<summary>#### By execution mode</summary>

Plugins may be:

- Linked as a binary code called from within the core\.
- Written in a [_domain\-specific language_](https://en.wikipedia.org/wiki/Domain-specific_language) \(_DSL_\) and [interpreted](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) by the core\.
- Communicated with over a network\.


</details>
### Summary

_Plugins_ allow for customization of a component’s behavior at the cost of increased complexity, poor testability and somewhat reduced performance\.

