<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Microkernel.png" alt="A diagram for Microkernel, in abstractness-subdomain-sharding coordinates." loading="lazy" width=100%/>
</a>
</div>

*Communism\.* Share resources among consumers\.

<ins>Known as:</ins> Microkernel \(Architecture\) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>) but [not](<Ambiguous patterns#microkernel>) [SAP](<Books referenced#sap>) and [FSA](<Books referenced#fsa>)\]\.

<ins>Structure:</ins> A layer of [*Orchestrators*](<Orchestrator>) over a [*Middleware*](<Middleware>) over a layer of [*Services*](<Services>)\.

<ins>Type:</ins> System topology, implementation\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| The system’s complexity is evenly distributed among the components | The API and SPIs are very hard to change |
| The resource providers are easy to replace | Performance is suboptimal |
| The components can have independent qualities | Latency is often unpredictable |
| A resource provider can be implemented and tested in isolation |  |
| Each application is sandboxed by the microkernel |  |
| The system is platform\-independent |  |

<ins>References:</ins> the Microkernel pattern in \[[POSA1](<Books referenced#posa1>)\]\.

While vanilla [*Plugins*](<Plugins>) and [*Hexagonal Architecture*](<Hexagonal Architecture>) keep the business logic in their monolithic *core* components, *Microkernel* treats the core as a thin [*Middleware*](<Middleware>) \(called *microkernel*\) that connects user\-facing applications \(*external services*\) to resource providers \(*internal services*\)\. The *resource* in question can be anything ranging from CPU time or RAM to business functions\. The external services communicate with the microkernel through its *API* while the internal services implement the microkernel's *service provider interfaces* \(*SPIs*\) \(usually there is one kind of internal service and an SPI per resource type\)\.

On one hand, the pattern is very specific and feels esoteric\. On the other – it is indispensable in many domains, with many more real\-life occurrences than would be expected\. *Microkernel* finds its place where there are a variety of applications that need to use multiple shared resources, with each resource being independent of others and requiring complex management\.

### Performance

The *microkernel*, being an extra layer of indirection, degrades performance\. The actual extent varies from a few percent for *OSes* and *virtualizers* to an order of magnitude for *scripts*\. There is also a more grievous aspect of performance degradation, namely that latency becomes unpredictable as soon as the system runs short of one of the shared resources: memory, disk space, CPU time, or even storage for deleted objects\. That is why [real\-time systems](<Four kinds of software#control-real-time-hardware-input>) rely on extremely minimalistic [real\-time OS](https://en.wikipedia.org/wiki/Real-time_operating_system)es or even run on bare metal\.

It is common to see system components communicate directly via shared memory or sockets bypassing the *microkernel* to alleviate the performance penalty which it introduces\.

### Dependencies

The *applications* depend on the *API* of the *microkernel* while the *providers* depend on its *SPIs*\. On one hand, that isolates the applications and providers from each other, letting them develop independently\. On the other hand, the microkernel’s API and SPIs should be very stable to support older versions of the components which the microkernel integrates\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Microkernel.png" alt="Applications depend on the API of the microkernel. Providers depend on its SPIs." loading="lazy" width=100%/>
</a>
</div>

### Applicability

*Microkernel* is <ins>applicable</ins> in:

- *Systems programming\.* You manage system resources and services which will be used by untrusted client applications\. Hide the real resources behind a trusted proxy layer\. Be ready to change the hardware platform without affecting the existing client code\.
- *Frameworks that integrate several subdomains\.* The microkernel component coordinates multiple specialized libraries\. Its API is a [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] for the functionality which it organizes\.
- *Scripting or* [*DSL*](https://en.wikipedia.org/wiki/Domain-specific_language)*s\.* The microkernel is an [*Interpreter*](#interpreter-script-domain-specific-language-dsl) \[[GoF](<Books referenced#gof>)\] which lets your clients’ code manage the underlying system\.


*Microkernel* <ins>does not fit</ins>:

- *Coupled domains\.* Any degree of coupling between the resource providers complicates the microkernel and its SPIs, and is likely to degrade performance, which, however, may be salvaged by introducing direct communication channels between the providers\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Microkernel.png" alt="Microkernel as a middleware and as an orchestrator; applications of Microkernel Architecture as Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

*Microkernel*:

- Is a specialization of [*Plugins*](<Plugins>)\.
- Is related to [*Backends for Frontends*](<Backends for Frontends (BFF)>), which is a layer of [*Orchestrators*](<Orchestrator>) over a layer of [*Services*](<Services>); *Microkernel* adds a [*Middleware*](<Middleware>) in between\.
- Is a kind of 2\-layered [*SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>) with an [*ESB*](<Orchestrator#enterprise-service-bus-esb>)\.
- The *microkernel* layer serves as \(implements\) a [*Middleware*](<Middleware>) for the upper \(*external*\) [*Services*](<Services>) and often makes an [*Orchestrator*](<Orchestrator>) for the lower \(*internal*\) *Services*\.
- May be implemented by a [*Mesh*](<Mesh>)\.


## Examples

*Microkernel* can appear in many forms:

- An [*Operating System*](#operating-system) shares hardware resources among many applications\.
- A [*Software Framework*](#software-framework-pluggable-component-framework) provides a unified interface to access several libraries\.
- A [*Virtualizer*](#virtualizer-hypervisor-container-orchestrator-distributed-runtime) maintains a generic interface to run guest software on any host OS and hardware\.
- An [*Interpreter*](#interpreter-script-domain-specific-language-dsl) executes client scripts in a sandbox\.
- A [*Configurator*](#configurator-configuration-file) sets up a system in accordance with a configuration file\.
- A [*Saga Engine*](#saga-engine) runs distributed transactions\.
- An [*AUTOSAR Classic Platform*](#autosar-classic-platform) provides automotive applications with access to any chip on board\.


### Operating System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/OS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/OS.png" alt="Each application communicates with its runtime interfacing the shared operating system kernel which communicates with device drivers that adapt hardware components." loading="lazy" width=100%/>
</a>
</div>

The original inspiration for *Microkernel*, namely *operating systems*, provides an almost perfect example of the pattern, even though their kernels are not that “micro\-” \(unless you are running [MINIX](https://en.wikipedia.org/wiki/Minix_3#Architecture) or [QNX](https://en.wikipedia.org/wiki/QNX#Technology)\)\. [Device *drivers*](<Services#inexact-device-drivers-pedestal>) \(*internal services*\) encapsulate available hardware resources \(see [*Pedestal*](<Hexagonal Architecture#pedestal>)\) and make them accessible to user\-space *applications* \(*external services*\) via an OS *kernel*\. *Drivers* for a given kind of subsystem \(e\.g\. network adapter or disk drive\) are polymorphic towards the kernel and match the hardware installed\. 

### Software Framework, Pluggable Component Framework

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Framework.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Framework.png" alt="A framework is a facade between a user application and several lower-level components." loading="lazy" width=100%/>
</a>
</div>

In a *Software Framework* or *Pluggable Component Framework* \[[DDD](<Books referenced#ddd>)\] the *microkernel* \(*abstract core* \[[DDD](<Books referenced#ddd>)\]\) is a [*Facade*](<Orchestrator>) \[[GoF](<Books referenced#gof>)\] that integrates a set of libraries and exposes a user\-friendly high\-level interface\. [PAM](https://docs.oracle.com/cd/E23824_01/html/819-2145/pam-01.html) looks like a reasonably good example\.

### Virtualizer, Hypervisor, Container Orchestrator, [Distributed Runtime](<Services#distributed-runtime-backend-actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Virtualizer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Virtualizer.png" alt="A virtualizer stands between user applications and several instances of an operating system each running on a separate computer." loading="lazy" width=100%/>
</a>
</div>

*Hypervisors* \(Xen\), PaaS and [FaaS](https://shivangsnewsletter.com/p/why-doesnt-cloudflare-use-containers), *container orchestrators* \(Kubernetes\) \[[DDS](<Books referenced#dds>)\], and distributed *actor frameworks* \(Akka, Erlang/Elixir/OTP\) use resources of the underlying computer\(s\) to run guest applications\. A hypervisor virtualizes the resources of a single computer while a distributed runtime manages those of multiple servers – in the last case there are several instances of the same kind of an *internal server* which abstracts a host system\.

### Interpreter, Script, Domain\-Specific Language \(DSL\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Interpreter.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Interpreter.png" alt="Each script runs over its instance of an interprester. All the interpreters share a set of libraries." loading="lazy" width=100%/>
</a>
</div>

User\-provided *scripts* are run by an *Interpreter* \[[GoF](<Books referenced#gof>)\] which also allows them to access a set of installed libraries\. The *Interpreter* is a microkernel, and the syntax of the script or [*DSL*](https://en.wikipedia.org/wiki/Domain-specific_language) which it interprets is the microkernel’s API\.

### Configurator, Configuration File

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Config%20file.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Config%20file.png" alt="A configurator runs at a system's startup, reads a configuration file, and sets up a system of services." loading="lazy" width=100%/>
</a>
</div>

*Configuration files* may be regarded as short\-lived [*scripts*](#interpreter-script-domain-specific-language-dsl) that configure the underlying modules at the start of the system\. The parser of the configuration file is a transient *microkernel*\.

### [Saga](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) Engine

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Saga%20engine.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Saga%20engine.png" alt="A saga engine calls several services while executing multiple short-lived sagas." loading="lazy" width=100%/>
</a>
</div>

A [*Saga*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) \[[MP](<Books referenced#mp>)\] orchestrates distributed transactions\. It may be written in a [*DSL*](https://en.wikipedia.org/wiki/Domain-specific_language) which requires a compiler or [interpreter](#interpreter-script-domain-specific-language-dsl), which is a *microkernel*, to execute\.

### AUTOSAR Classic Platform

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/AUTOSAR%20classic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/AUTOSAR%20classic.png" alt="AUTOSAR Classic defines three segmented layers: applications, runtime environment with a shared Virtual Functional Bus, and basic software with generic and hardware-specific services." loading="lazy" width=100%/>
</a>
</div>

The [notorious](https://www.reddit.com/r/embedded/comments/leq366/comment/gmiq6d0/) [automotive standard](https://www.autosar.org/fileadmin/standards/R20-11/CP/AUTOSAR_EXP_VFB.pdf), though inspired by [*SOA*](<Service-Oriented Architecture (SOA)#misapplied-automotive-soa>), is structured as a distributed / virtualized *Microkernel*\. The application layer comprises a network of *software components* spread out over hundreds of chips which are, for some secret reason, called *electronic control units* \(*ECU*s\)\. Both communication paths between the software components and much of the system’s code are static \(auto\-generated at compilation time\)\. A software component may access hardware of its ECU via standard interfaces\.

The *microkernel* shows up as *Virtual Functional Bus* \(*VFB*\) which, as a *distributed* [*Middleware*](<Middleware>), provides communication between the *applications* by virtualizing multiple *Runtime Environments* \(*RTEs*\) – the local [system interfaces](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_EXP_LayeredSoftwareArchitecture.pdf)\.

## Summary

*Microkernel* is a ubiquitous approach to sharing resources among consumers, where both resource providers and consumers may be written by external companies\.

| \<\< [Hexagonal Architecture](<Hexagonal Architecture>) | ^ [Implementation metapatterns](<Implementation metapatterns>) ^ | [Mesh](<Mesh>) \>\> |
| --- | --- | --- |