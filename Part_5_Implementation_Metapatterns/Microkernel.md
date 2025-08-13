## Microkernel

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

_Communism\._ Share resources among consumers\.

<ins>Known as:</ins> Microkernel \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3) but [not](../Part_6_Analytics/Ambiguous_patterns.md#microkernel) [SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp) and [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.

<ins>Aspects:</ins>

- [Middleware](../Part_3_Extension_Metapatterns/Middleware.md#middleware),
- [Orchestrator](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.


<ins>Variants:</ins>

- Operating System,
- Software Framework,
- Virtualizer / Hypervisor / Container Orchestrator \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Distributed Runtime,
- Interpreter \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] / Script / Domain\-Specific Language \(DSL\),
- Configurator / Configuration File,
- Saga Engine,
- [AUTOSAR Classic Platform](https://www.autosar.org/fileadmin/standards/R20-11/CP/AUTOSAR_EXP_VFB.pdf)\.


<ins>Structure:</ins> A layer of [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) over a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) over a layer of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\.

<ins>Type:</ins> Implementation\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| The system’s complexity is evenly distributed among the components | The API and SPIs are very hard to change |
| Polymorphism of the resource providers | Performance is suboptimal |
| The components can have independent qualities | Latency is often unpredictable |
| A resource provider can be implemented and tested in isolation |  |
| Each application is sandboxed by the microkernel |  |
| The system is platform\-independent |  |


<ins>References:</ins> Microkernel pattern in \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\]\.

While vanilla [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) and [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) keep the business logic in the monolithic _core_ component, _Microkernel_ treats the core as a thin [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) \(called _microkernel_\) that connects user\-facing applications \(_external services_\) to resource providers \(_internal services_\)\. The _resource_ in question can be anything ranging from CPU time or RAM to business functions\. The external services communicate with the microkernel through its _API_ while the internal services implement the microkernel's _service provider interfaces_ \(_SPIs_\) \(usually there is a kind of internal service and an SPI per resource type\)\.

On one hand, the pattern is very specific and feels esoteric\. On the other – it is indispensable in many domains, with many more real\-life occurrences than would be expected\. _Microkernel_ finds its place where there are a variety of applications that need to use multiple shared resources, with each resource being independent of others and requiring complex management\.

<details>
<summary>#### Performance</summary>

The _microkernel_, being an extra layer of indirection, degrades performance\. The actual extent varies from a few percent for _OSes_ and _virtualizers_ to an order of magnitude for _scripts_\. A more grievous aspect of performance is that latency becomes unpredictable as soon as the system runs short of one of the shared resources: memory, disk space, CPU time, or even storage for deleted objects\. That is why [real\-time systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) rely on minimalistic [real\-time OS](https://en.wikipedia.org/wiki/Real-time_operating_system)es or even run on bare metal\.

It is common to see system components communicate directly via shared memory or sockets bypassing the _microkernel_ to alleviate the performance penalty it introduces\.

</details>
<details>
<summary>#### Dependencies</summary>

The _applications_ depend on the _API_ of the _microkernel_ while the _providers_ depend on its _SPIs_\. On one hand, that isolates the applications and providers from each other, letting them develop independently\. On the other hand, the microkernel’s API and SPIs should be very stable to support older versions of the components which the microkernel integrates\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Microkernel_ is <ins>applicable</ins> in:

- _System programming\._ You manage system resources and services which will be used by untrusted client applications\. Hide the real resources behind a trusted proxy layer\. Be ready to change the hardware platform without affecting existing client code\.
- _Frameworks that integrate several subdomains\._ The microkernel component coordinates multiple specialized libraries\. Its API is a _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] for the managed functionality\.
- _Scripting or [DSL](https://en.wikipedia.org/wiki/Domain-specific_language)s\._ The microkernel is an _Interpreter_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] which lets your clients’ code manage the underlying system\.


_Microkernel_ <ins>does not fit</ins>:

- _Coupled domains\._ Any degree of coupling between the resource providers complicates the microkernel and its SPIs and is likely to degrade performance which, however, may be salvaged by introducing direct communication channels between the providers\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

_Microkernel_:

- Is a specialization of [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\.
- Is related to [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff), which is a layer of [_Orchestrators_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) over a layer of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services); _Microkernel_ adds a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) in between\.
- Is a kind of 2\-layered [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#enterprise-soa) with an [_ESB_](../Part_3_Extension_Metapatterns/Combined_Component.md#enterprise-service-bus-esb)\.
- The _microkernel_ layer serves as \(implements\) a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) for the upper \(_external_\) [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) and often makes an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) for the lower \(_internal_\) _Services_\.
- May be implemented by [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\.


</details>
### Variants

_Microkernel_ can appear in many forms:

<details>
<summary>#### Operating System</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/OS.png" alt="OS" width=100% align="middle"/>

The original inspiration for _Microkernel_, namely _operating systems_, provides an almost perfect example of the pattern, even though their kernels are not that “micro\-” \(unless you are running [MINIX](https://en.wikipedia.org/wiki/Minix_3#Architecture) or [QNX](https://en.wikipedia.org/wiki/QNX#Technology)\)\. [Device _drivers_](../Part_2_Basic_Metapatterns/Services.md#inexact-device-drivers) \(_internal services_\) encapsulate available hardware resources and make them accessible to user\-space _applications_ \(_external services_\) via an OS _kernel_\. _Drivers_ for a given kind of subsystem \(e\.g\. network adapter or disk drive\) are polymorphic towards the kernel and match the hardware installed\. 

</details>
<details>
<summary>#### Software Framework</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Framework.png" alt="Framework" width=100% align="middle"/>

The _microkernel_ is a [_Facade_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] that integrates a set of libraries and exposes a user\-friendly high\-level interface\. [PAM](https://docs.oracle.com/cd/E23824_01/html/819-2145/pam-01.html) looks like a reasonably good example\.

</details>
<details>
<summary>#### Virtualizer, Hypervisor, Container Orchestrator, Distributed Runtime</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Virtualizer.png" alt="Virtualizer" width=100% align="middle"/>

_Hypervisors_ \(Xen\), PaaS and [FaaS](https://shivangsnewsletter.com/p/why-doesnt-cloudflare-use-containers), _container orchestrators_ \(Kubernetes\) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\], and distributed _actor frameworks_ \(Akka, Erlang/Elixir/OTP\) use resources of the underlying computer\(s\) to run guest applications\. A hypervisor virtualizes the resources of a single computer while a distributed runtime manages those of multiple servers – in the last case there are several instances of the same kind of an _internal server_ which abstracts a host system\.

</details>
<details>
<summary>#### Interpreter, Script, Domain\-Specific Language \(DSL\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Interpreter.png" alt="Interpreter" width=100% align="middle"/>

User\-provided _scripts_ are run by an _Interpreter_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] which also allows them to access a set of installed libraries\. The _Interpreter_ is a microkernel, and the syntax of the script or [_DSL_](https://en.wikipedia.org/wiki/Domain-specific_language) it interprets is the microkernel’s API\.

</details>
<details>
<summary>#### Configurator, Configuration File</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Config file.png" alt="Config file" width=100% align="middle"/>

_Configuration files_ may be regarded as short\-lived _scripts_ that configure the underlying modules at the start of the system\. The parser of the configuration file is a transient _microkernel_\.

</details>
<details>
<summary>#### Saga Engine</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Saga engine.png" alt="Saga engine" width=100% align="middle"/>

A [_Saga_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator) \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] orchestrates distributed transactions\. It may be written in a _DSL_ which requires a compiler or interpreter, which is a _microkernel_, to execute\.

</details>
<details>
<summary>#### AUTOSAR Classic Platform</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/AUTOSAR classic.png" alt="AUTOSAR classic" width=100% align="middle"/>

The [notorious](https://www.reddit.com/r/embedded/comments/leq366/comment/gmiq6d0/) [automotive standard](https://www.autosar.org/fileadmin/standards/R20-11/CP/AUTOSAR_EXP_VFB.pdf), though promoted as [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#misapplied-automotive-soa), is structured as a distributed / virtualized _Microkernel_\. The application layer comprises a network of _software components_ spread out over hundreds of chips which are, for some secret reason, called _electronic control units_ \(_ECU_s\)\. The communication paths between the software components and much of the code are static \(auto\-generated at compilation time\)\. A software component may access hardware of its ECU via standard interfaces\.

The _microkernel_ shows up as _Virtual Functional Bus_ \(_VFB_\) which, as a _distributed [Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), provides communication between the _applications_ by virtualizing multiple _Runtime Environments_ \(_RTEs_\) – the local [system interfaces](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_EXP_LayeredSoftwareArchitecture.pdf)\.

</details>
### Summary

_Microkernel_ is a ubiquitous approach to sharing resources among consumers, where both resource providers and consumers may be written by external companies\.

