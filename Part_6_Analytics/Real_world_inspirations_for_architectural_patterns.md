## Real\-world inspirations for architectural patterns

As architectural patterns are usually technology\-independent, they must mostly be shaped by the foundational principles of software engineering\. And because the same principles are likely at work at every level of a software system, we may expect similar structures to appear on many levels of software, given similar circumstances – which is not always attainable, for the system\-wide scope \(which means that there are multiple clients and libraries\) and distributed nature \(which deals with faults of individual components\) of many patterns of system architecture don’t have direct counterparts in smaller single\-process software\. Thus we expect to observe a fractal nature for the more generic patterns while narrowly specialized ones are present at only one or two scopes of software design\.

Another thought to consider is that it’s not in human nature to invent something new – we are much more adept in imitating and combining whatever we see around us\. That is why it’s so hard to find a genuine xenopsychology in literature or movies – to the extent that the eponymous Alien is just an overgrown [parasitoid wasp](https://en.wikipedia.org/wiki/Parasitoid_wasp)\. Hence there is another pathway to pursue – identifying the patterns which we know from software engineering in the world around us, as the authors of \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] did decades ago\.

Let’s go\!

### Basic metapatterns

The basic patterns lay the foundation for any system by paving ways to _divide_ it into components to _conquer_ its [complexity](../Part_1_Foundations/Modules_and_complexity.md#modules-and-complexity)\. We are going to observe them all around:

<details>
<summary>#### Monolith</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Monolith.png" alt="Monolith" width=96% align="middle"/>

[_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) means encapsulation – we use the thing without looking inside:

- You interact with your dog \(or your smartphone\) through their interface without thinking of their internals\.
- A function exposes its name, arguments and, probably, some comments\. The implementation is hidden from its users\.
- An object has a list of public methods\.
- A module or a library exports several functions for use by its clients\.
- A program is configured through its command line parameters and managed through its [CLI](https://en.wikipedia.org/wiki/Command-line_interface)\. We don’t care how the Linux utilities \(e\.g\. _top_ or _cat_\) work – we just run them\.
- A whole distributed system may be hidden behind a web page in your browser – and you never imagine its complexity unless you have worked on something of a kind\.


</details>
<details>
<summary>#### Shards</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Shards.png" alt="Shards" width=95% align="middle"/>

[_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) is about having multiple instances of something, which often differ in their data:

- A company employs many programmers to accelerate development of its projects\.
- Carrying two mobile phones from different operators fits this pattern as well\.
- This is how they make modern processors more powerful: by adding more cores, not by running them faster\.
- Objects in OOP are the perfect example of having multiple instances that vary in their data\.
- Running several shells in Linux is a kind of sharding\.
- A client application of a multi\-user online game is a shard\.


</details>
<details>
<summary>#### Layers</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Layers.png" alt="Layers" width=95% align="middle"/>

[_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) is the separation of responsibilities between external and internal components:

- In winter we wear soft clothes on our body, a warm sweater over them, and a wind\-proof jacket as the external layer\.
- An object comprises high\-level public methods, low\-level privates, and data\.
- An OS has a UI which runs over user\-space software over an OS kernel over device drivers over the hardware\.
- Your web browser executes a frontend which communicates to a backend which uses a database\.


</details>
<details>
<summary>#### Services</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Services.png" alt="Services" width=95% align="middle"/>

[_Services_](../Part_2_Basic_Metapatterns/Services.md#services) boil down to composition and [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns):

- We have legs, arms, and other specialized members\.
- A gadget contains specialized chips for activities it supports\.
- \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] advocates for an object to incorporate smaller objects \(composition over inheritance\)\.
- Applications often delegate parts of their logic to specialized modules or libraries\.
- An OS dedicates a driver for each piece of hardware installed\. Moreover, it provides many tools to its users – instead of tackling all the user needs within the kernel\.
- \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] describes the way to subdivide a large system into loosely coupled components\.


</details>
<details>
<summary>#### Pipeline</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Pipeline.png" alt="Pipeline" width=95% align="middle"/>

[_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) is about the stepwise transformation of data:

- The pattern got its name from real\-world plumbing\.
- You’ll see similar arrangements in [cellular metabolism](https://en.wikipedia.org/wiki/Metabolism)\.
- It is the basis for [functional programming](../Part_1_Foundations/Arranging_communication.md#functional-decentralized-streaming-paradigm--choreography)\.
- Linux command line tools are often skillfully composed into pipelines\.
- Hardware is full of pipelines: from [CPU](https://en.wikipedia.org/wiki/Instruction_pipelining) and [GPU](https://en.wikipedia.org/wiki/Graphics_pipeline) to audio and video processing\.
- Finally, a UI wizard passes its users through a series of screens\.


</details>
### Extension metapatterns

An extension pattern encapsulates one or two aspects of the system’s implementation\. It may appear only on design levels which have those particular aspects:

<details>
<summary>#### Middleware</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Middleware.png" alt="Middleware" width=100% align="middle"/>

A [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) abstracts scaling and/or intercommunication:

- The network of post offices is a middleware – you push the letter into a mailbox and it automagically appears at its destination’s door\.
- A [bus depot](https://en.wikipedia.org/wiki/Bus_depot) may mean a bus garage which deploys as many buses as needed to service the traffic or a bus station where people come to have a ride, regardless of the exact vehicle model they’ll take\.
- Hardware is full of another kind of [buses](https://en.wikipedia.org/wiki/Bus_(computing)) that unify means of communication\.
- TCP and UDP sockets hide the details of the underlying network\.
- A distributed [actor framework](../Part_2_Basic_Metapatterns/Services.md#actors) allows an actor to address another actor without knowing where it is deployed\.


</details>
<details>
<summary>#### Shared Repository</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Shared Repository.png" alt="Shared Repository" width=100% align="middle"/>

A [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) provides data storage and/or data change notifications:

- Everybody in the room may use a ~black~whiteboard to express and exchange their ideas\.
- An Internet forum works in a similar way – people post their arguments there for others to see them and get notified on answers\.
- RAM and CPU caches are kinds of shared repositories\. CPU caches are [kept synchronized through notifications](https://en.wikipedia.org/wiki/Cache_coherency_protocols_(examples))\.
- _Observer_ \[[GoF](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.biwhq98sqmss)\] is about getting notified when a shared object changes\.
- Services or service instances may share a database\.


</details>
<details>
<summary>#### Proxy</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Proxy.png" alt="Proxy" width=100% align="middle"/>

A [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) isolates a system from its environment by translating between internal and external protocols and/or implementing generic aspects of communication:

- You may need a translator to understand foreign people or have a secretary to deal with routine tasks\. A local guide combines both roles\.
- An adapter makes several hardware plugs \(or software frameworks\) compatible\.
- Your Wi\-Fi router is a proxy between your laptop and the Internet\.
- A compiler is a kind of proxy between source code and bytecode\.


</details>
<details>
<summary>#### Orchestrator</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Orchestrator.png" alt="Orchestrator" width=100% align="middle"/>

An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) integrates several components by implementing high\-level use cases and/or keeping them in sync:

- A taxi driver orchestrates his car’s internals\.
- A _Facade_ \[[GoF](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.biwhq98sqmss)\] provides a high\-level interface for a system while a _Mediator_ \[[GoF](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.biwhq98sqmss)\] integrates a system by spreading changes initiated by the system’s components\.
- A linker composes a working program out of disjunct modules\.


</details>
### Fragmented metapatterns

A fragmented pattern uses small specialized components to approach a case which is hard to resolve with more generic means\. The high degree of specialization leads to even fewer examples:

<details>
<summary>#### Polyglot Persistence</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Polyglot Persistence.png" alt="Polyglot Persistence" width=100% align="middle"/>

[_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) is about having multiple containers for data:

- A warehouse or a cargo ship has dedicated storage areas with extra facilities for combustible, toxic, and frozen goods\.
- A computer has CPU caches, RAM, flash, and hard drives for temporary or permanent data storage\.
- There are map, list, and array – each with its pros and cons\. A large class would often use two or three kinds of containers and not without reason\.


</details>
<details>
<summary>#### Backends for Frontends</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Backends for Frontends.png" alt="Backends for Frontends" width=100% align="middle"/>

[_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) is about treating different kinds of clients individually:

- A bank is likely to reserve a couple of employees to serve rich clients\.
- A Wi\-Fi router has many management interfaces: web, mobile application, CLI, and probably [TR\-069](https://en.wikipedia.org/wiki/TR-069)\.
- A multiplayer game may provide desktop and mobile client applications\.


</details>
<details>
<summary>#### Service\-Oriented Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Service-Oriented Architecture.png" alt="Service-Oriented Architecture" width=100% align="middle"/>

[_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) applies OOP techniques, including component reuse, to deal with complex systems:

- That’s what you have inside your car\. Many of its internals rely on the car’s battery for power supply instead of having a small battery installed inside every component\.
- Cities are built in the same way – schools, markets, and railways serve multiple houses\.
- It’s the same with user space of operating systems: there is a shared UI framework which interfaces with as\-many\-as\-needed applications, each of which calls shared libraries \(DLLs\)\.


</details>
<details>
<summary>#### Hierarchy</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

[_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) distributes system’s complexity over multiple levels:

- This is how large companies and armies are managed\.
- Large projects are made of services which contain modules which contain classes which contain methods\.


</details>
### Implementation metapatterns

An implementation pattern highlights the peculiar internal arrangements of a component\. Such patterns are deeply specialized:

<details>
<summary>#### Plugins</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Plugins" width=100% align="middle"/>

[_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) make a component’s behavior flexible through delegating its parts to small external additions:

- This is how we use tools for our work – a man becomes a digger when given a shovel\.
- _Strategy_ \[[GoF](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.biwhq98sqmss)\] is the thing\.


</details>
<details>
<summary>#### Hexagonal Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=100% align="middle"/>

[_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) protects the internals of a system from its environment:

- A drill or a screwdriver has replaceable bits\.
- _OS Abstraction Layer_ and _Hardware Abstraction Layer_ in embedded systems or _Anti\-Corruption Layer_ in \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\] are all about that\.


</details>
<details>
<summary>#### Microkernel</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Microkernel" width=100% align="middle"/>

[_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) shares the goods of resource providers among resource users:

- It’s like a bank that takes money from the rich to distribute them among the poor\.
- This is what an OS is for\. Its scheduler shares the CPU, the memory subsystem shares RAM, while the device drivers provide access to the peripherals\.
- Cloud services are based on sharing computation resources among clients\.


</details>
<details>
<summary>#### Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Mesh" width=100% align="middle"/>

[_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) is like grassroots movements – self\-organizing and survival through redundancy:

- Ants and bees are small, autonomous, and efficient\. Their strength comes from their numbers\.
- Road networks and power grids don’t collapse if some of their components are damaged as they are highly redundant\.
- Torrents, mobile communications, and the Internet infrastructure are known for their robustness\.


</details>
### Summary

Architectural patterns have parallels in the natural world, our society and/or different levels of computer hardware and software\. Learning about them helps us feel the driving forces behind patterns and be more flexible and creative in using the patterns we know and devising new ones\.

