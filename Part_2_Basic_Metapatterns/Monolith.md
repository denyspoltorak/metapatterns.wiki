## Monolith

Let’s take a look at the simplest possible [metapattern](../Metapatterns.md#metapatterns) – _Monolith_ – and see what it can teach us\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Monolith.png" alt="Monolith" width=100% align="middle"/>

_Keep it simple, stupid\!_ If you don’t need a modular design, why bother?

<ins>Known as:</ins> Monolith\.

<ins>Variants:</ins> 

By internal structure:

- True Monolith / [Big Ball of Mud](http://laputan.org/mud/),
- \(misapplied\) Layered Monolith \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\],
- \(misapplied\) Modular Monolith \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] \(Modulith\),
- \(inexact\) Plugins \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] and Hexagonal Architecture\.


By mode of action:

- [Reactor](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\], 
- [Proactor](https://hillside.net/plop/plop97/Proceedings/pyarali.proactor.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\], 
- \(inexact\) [Half\-Sync/Half\-Async](https://www.dre.vanderbilt.edu/~schmidt/PDF/PLoP-95.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\],
- \(inexact\) [\(Re\)Actor\-with\-Extractors](http://ithare.com/multi-coring-and-non-blocking-instead-of-multi-threading-with-a-script/3/)\.


<ins>Structure:</ins> A monoblock with no strong internal modularity\.

<ins>Type:</ins> Main, root of the hierarchy of metapatterns\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Rapid start of development | Quickly deteriorates with project growth |
| Easy debugging | Hard to develop with multiple teams |
| Best latency | Does not scale |
| Low resource consumption | Lacks support for conflicting forces |
| The system’s state is self\-consistent | Any failure crashes the entire system |


<ins>References:</ins> [Big Ball of Mud](http://www.laputan.org/mud/) for a philosophical discussion, [my article](https://itnext.io/introduction-to-software-architecture-with-actors-part-2-on-handling-messages-940c62cb06dc) and \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] for subtypes of _Monolith_, Martin Fowler’s discussion on [starting development with _Monolith_](https://martinfowler.com/bliki/MonolithFirst.html), \[[MP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#lddd)\] for the [definition of _monolithic hell_](https://livebook.manning.com/book/microservices-patterns/chapter-1/25) and a post describing the [first\-hand experience of it](https://news.ycombinator.com/item?id=18442941)\.

We distance ourselves from the [systems architecture’s definition](../Part_6_Analytics/Ambiguous_patterns.md#monolith) of _Monolith_ as a single unit of deployment because our main focus lies with the internal structure of systems\. Instead, we will use the old definition of a _monolithic_ application as a cohesive lump of code containing no discernible components \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa), [POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\]\.

A _Monolith_ is non\-modular \(not divided by interfaces\) along all the structural dimensions\. Its thorough cohesiveness is both its blessing \(single\-step debugging, system\-wide optimizations\) and its curse \(messy code, no scalability of development and deployment, zero flexibility\)\.

<details>
<summary>#### Performance</summary>

On one hand, monolithic applications provide perfect opportunities for performance optimizations as every piece of code is readily accessible from any other\. On the other hand, if the application is stateful, access to the state may [limit the performance benefit](https://stackoverflow.com/questions/16571381/degrading-performance-when-increasing-number-of-cores) of using multiple CPU cores\. Furthermore, large _Monoliths_ may become too messy for programmers to identify and too complicated and fragile to implement any non\-local optimizations that could drastically improve performance\.

> There are many kinds of bottlenecks which limit an application’s performance\. As soon as you change your code to use multiple CPU cores you may find that the program’s throughput [is constrained](https://en.wikipedia.org/wiki/Resource_contention) by the speed of your hard drive or network interface\. And when you upgrade those two, you may well hit something more subtle, like OS interrupts or [CPU cache coherence](https://www.youtube.com/watch?v=wGSSUSeaLgA)\. 

Overall, tiny _Monoliths_ provide the best latency and throughput per CPU core\. Larger performance\-critical projects may need to partition the code into [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) so that any manually optimized part remains small enough to be manageable\. Higher throughput is attainable through distributing the software over multiple computers: [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) employ several copies of the whole system while a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) may run each step of data processing on a separate server\.

</details>
<details>
<summary>#### Dependencies</summary>

Even though a _Monolith_ is a single module, meaning that there are no dependencies among its parts \(in fact, everything depends on everything\), it still may depend on some external components or services which it uses\. Those dependencies tend to cause [_vendor lock\-in_](https://en.wikipedia.org/wiki/Vendor_lock-in) or make the software OS\- or hardware\-dependent\. [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) \(including [_MVP_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewpresenter-mvp-modelviewadapter-mva-modelviewviewmodel-mvvm-model-1-mvc1-documentview) and [_MVC_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine)\) decouples a monolithic implementation from its dependencies by isolating the latter behind [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository)\.

</details>
<details>
<summary>#### Applicability</summary>

_Monolith_ is <ins>good</ins> for cases which are harmed by the introduction of modularity:

- _Tiny projects\._ The project is relatively small \(below 10 000 lines\) and the requirements will never change \(e\.g\. you need to implement an application for running a specific mathematical calculation or a library supporting a well\-established communication protocol\)\.
- _Ultra optimization\._ You already have a working and thoroughly optimized system, but you still need that extra 5% performance improvement achievable through merging all the components together\.
- _Low latency\._ If you need ultra low latency for the entire application, any asynchronous communication between its modules is not a viable option\. Example: high\-frequency trading\.
- _Prototyping\._ You are writing a prototype in a domain you are not familiar with, gathering requirements in the process\. Chances for a correct initial identification of weakly coupled subdomains \(to become modules or services\) are [quite low](https://martinfowler.com/bliki/MonolithFirst.html) and it is worse to have wrong module boundaries than to use no modules at all\. [At the later stages](../Part_6_Analytics/Architecture_and_product_life_cycle.md#architecture-and-product-life-cycle) of the project, when you will know the domain much better and your users will have approved the initial implementation, you will be able to split the system into components in a much better way, if and when that will be needed\. Nevertheless, you may already know enough to apply [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) which keep the business logic monolithic while isolating it from the periphery and third\-party libraries\.
- _Quick and dirty\._ You are out of time and money and need to show your customers something right now\. There is no time to think, no money to perfect the code, and no day after tomorrow\.


_Monolith_ <ins>should be avoided</ins> when we need modules:

- _Incompatible forces\._ There are [conflicting _forces_](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#conflicting-forces) \(non\-functional requirements\) for different subsets of functionality\. They require splitting the system into \(usually asynchronous\) components each of which is specifically designed to satisfy its own subset of forces\. Your main tool is the careful selection of appropriate technologies and architectures on a per component basis which may allow the project to satisfy all the non\-functional requirements even if the task looks impossible during the initial analysis\.
- _Long\-running projects\._ The project is going to evolve over time and you believe you can predict the general direction of the future changes\. Modularity brings flexibility which you will need for sure\.
- _Larger codebases\._ The project grows above average size \(100 000 lines of code\)\. If you don’t split it into smaller components it will grow into a [monolithic hell](https://livebook.manning.com/book/microservices-patterns/chapter-1/25) with development and debugging slowing down year after year till it reaches [terminal stage](https://news.ycombinator.com/item?id=18442941)\. Slow development is a waste of money, both in salary and in time to market\.
- _Multiple teams\._ You have multiple teams to work on the project\. Inter\-team communication is hard and error\-prone whereas merging several teams together is known to greatly reduce the programmers’ productivity \(which peaks with teams of 5 or less members\)\. Explicit interfaces between components will formalize interdependencies between the teams, lowering communication overhead\.
- _Fault tolerance\._ Your domain requires fault tolerance which is next to impossible for large monolithic applications\.
- _Resource\-limited\._ Your project is too resource\-hungry for commodity hardware\. Even if you buy the best server for its needs right now, it is going to crave more tomorrow \(or on the next Black Friday\)\.
- _Distributed setup\._ Your project needs to run on multiple hardware devices\. One of common examples is a [web service](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution) containing frontend and backend\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Monolith.png" alt="Monolith" width=100% align="middle"/>

_Monolith_:

- Can be extended with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), or turned into a [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) or [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\.
- Yields [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers), [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), or [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) if divided along the _abstractness_, _subdomain_, or _sharding_ dimensions, correspondingly\. All the known architectures are combinations of those three metapatterns\.
- Is the bird’s\-eye view of any architecture\.


</details>
### Variants by the internal structure

_Monoliths_ are the atoms to create more complex architectures from, the opaque building blocks, each of which satisfies a consistent set of forces\. Any individual component of a more complex architecture either is monolithic or encapsulates another architectural pattern, decomposable into _Monoliths_, and any architecture looks monolithic to its clients\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/MonolithAsUnzoomed.png" alt="MonolithAsUnzoomed" width=100% align="middle"/>

There is a misunderstanding because _software architecture_ inspects the internals of _applications_ at the level of _modules_ or even classes while _systems architecture_ deals with _distributed systems_ and operates _deployment units_ which tend to incorporate multiple modules or even applications\. Each branch of the architecture [calls](../Part_6_Analytics/Ambiguous_patterns.md#monolith) its atomic unit a _Monolith_, leading to the term sticking both to a _module that cannot be subdivided_, as in \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] and \[[POSA1](../Part_3_Extension_Metapatterns/Shared_Repository.md#blackboard)\], and to a _\(sub\)system which must be deployed together_, as in present\-day literature\.

As we aspire to build a unified classification for both distributed and local systems, we must treat both kinds of components in the same way, whether they are [distributed services](../Part_2_Basic_Metapatterns/Services.md#distributed-services-servicebased-architecture-spacebased-architecture-microservices), [co\-located _Actors_](../Part_2_Basic_Metapatterns/Services.md#distributed-runtime-function-as-a-service-faas-including-nanoservices-backend-actors), or [in\-process modules](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors)\. Thus, for the scope of the current book, we will follow the definition of _Monolith_ from \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\]: “Tight coupling leads to _monolithic_ systems, where you can't change or remove a class without understanding and changing many other classes”\. Still, we need to account for a couple of misnomers from system architecture\.

<details>
<summary>#### True Monolith, Big Ball of Mud</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/True Monolith.png" alt="True Monolith" width=83% align="middle"/>

A true _Monolith_ features [no clear internal structure](http://laputan.org/mud/)\. If it has any components, they are so tightly coupled that the entire thing behaves as a single cohesive module\. This is what we explore in the current chapter\.

</details>
<details>
<summary>#### \(misapplied\) Layered Monolith</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Layered Monolith.png" alt="Layered Monolith" width=81% align="middle"/>

When they say [_Layered Monolith_](../Part_2_Basic_Metapatterns/Layers.md#synchronous-layers-layered-monolith) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\], that refers to a non\-distributed application with a layered structure, which is a proper [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) architecture and will be discussed in the corresponding chapter\. It is called a _Monolith_ for the [sole reason that it is not distributed](../Part_6_Analytics/Ambiguous_patterns.md#monolith)\. Nevertheless, _Layers_ resemble _Monolith_ in many aspects, including easy debugging and the risk of outgrowing the comfort zone of developers\.

</details>
<details>
<summary>#### \(misapplied\) Modular Monolith \(Modulith\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Modular Monolith.png" alt="Modular Monolith" width=88% align="middle"/>

A [_Modular Monolith_](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors) \(_Modulith_\) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] is a single\-process application subdivided into modules that correspond to subdomains\. If the modules communicate via in\-process messaging, the architecture is nearly identical to coarse\-grained [_Actors_](../Part_2_Basic_Metapatterns/Services.md#actors), thus it is a _Monolith_ only in name\. _Modulith_ [is a kind of](https://en.wikipedia.org/wiki/Duck_typing) [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) – it supports development by multiple teams and the asynchronous variant is hard to debug\. The relation to _Monolith_ is mostly limited to the inability to scale individual parts of the system\.

</details>
<details>
<summary>#### \(inexact\) Plugins and Hexagonal Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Hexagonal Monolith.png" alt="Hexagonal Monolith" width=91% align="middle"/>

[_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] and [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) extend a \(sub\)system with external components\. These architectures can be applied to a _Monolith_ without drastically changing its properties – it still remains relatively easy to write and debug but hard to support when outgrown\. Therefore, we will not currently discuss these modifications, mainly because each of them has a dedicated chapter\.

</details>
### Variants by the mode of action

Let’s take a look inside a _Monolith_\.

Any software module reacts to incoming events or data and produces outgoing events or data\. But there are a few basic ways to implement that cycle:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Subtypes of Monolith.png" alt="Subtypes of Monolith" width=99% align="middle"/>

<details>
<summary>#### Single\-threaded Reactor \(one thread, one task\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Reactor - Single Thread.png" alt="Reactor - Single Thread" width=99% align="middle"/>

In a [_Reactor_](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] a single thread waits for an incoming event or data packet, processes it with blocking calls to the underlying OS, hardware, and external dependencies and returns the result, rinse and repeat\.

That makes sense when the module owns and provides access to a hardware component which cannot do several actions at once, for example, a communication bus or a HDD firmware capable of a single read or write at any given moment\.

</details>
<details>
<summary>#### Multi\-threaded Reactor \(a thread per task\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Reactor - Multiple Threads.png" alt="Reactor - Multiple Threads" width=99% align="middle"/>

A [_Reactor_](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] may employ multiple threads by having a [_pool_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of them waiting for a request or data to come\. The incoming event activates a thread, which becomes dedicated to processing it, does several blocking calls and, finally, sends back a response\. When the request processing is complete, the thread returns to the pool of idle threads to wait for the next event to process\.

This is the default simple & stupid implementation of backend services\. Its pitfalls include contention for shared resources, deadlocks, and high memory consumption by OS\-level threads\.

</details>
<details>
<summary>#### Proactor \(one thread, many tasks\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Proactor.png" alt="Proactor" width=99% align="middle"/>

In [_Proactor_](https://hillside.net/plop/plop97/Proceedings/pyarali.proactor.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] a single thread processes all of the incoming events, both from the module’s clients and from the hardware or dependencies it manages\. When an event is received, the thread goes through a short piece of corresponding business logic \(_event handler_\) which usually does one or more non\-blocking actions, such as sending messages to other components, writing to registers of the managed hardware, or initiating an async I/O\. As soon as the event handler returns, the thread becomes ready to process further events\. As the thread never blocks, it is resource\-efficient and serves many interleaved tasks\.

This approach is good for real\-time systems where thread synchronization is largely forbidden because of the associated delays and for reactive [control](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) applications which mostly adapt to the environment instead of running pre\-programmed scenarios\. The drawback is very poor structure of the code and debuggability as any complex behavior is broken into many independent event handlers\.

</details>
<details>
<summary>#### \(inexact\) Half\-Sync/Half\-Async \(coroutines or fibers\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Half-Sync Half-Async.png" alt="Half-Sync Half-Async" width=99% align="middle"/>

[_Half\-Sync/Half\-Async_](https://www.dre.vanderbilt.edu/~schmidt/PDF/PLoP-95.pdf) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1)\] originally described the interaction between user space and kernel threads in operating systems which is not much different from that behind coroutines and fibers\. A single thread \(or a thread pool with one thread per CPU core\) handles all the incoming events and switches its call stack in the process\.

Every incoming request is allocated a call stack which stores the processing state \(local variables and methods called\) of the request\. When it needs to access an external component, the [runtime system](https://en.wikipedia.org/wiki/Runtime_system) saves the request’s stack, does a non\-blocking call, and the execution thread returns to its original stack to wait for any new event to handle while the request processing stack remains frozen until the action it has initiated completes asynchronously\. Then the runtime switches the execution thread back to the stored request’s stack and continues processing the request until it completes and its stack is deleted\.

This makes programming and debugging feel as easy as they are with [_Reactor_](#singlethreaded-reactor-one-thread-one-task) \(imperative style\) while retaining the low resource consumption and high performance of [_Proactor_](#proactor-one-thread-many-tasks) \(reactive paradigm\)\. Coroutines and fibers are used in highly efficient [game engines](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine) and [databases](https://docs.seastar.io/master/tutorial.html#coroutines)\. Though _Half\-Sync/Half\-Async_ has two layers \(is not truly monolithic\), I believe it belongs next to _Reactor_ and _Proactor_ which make up its upper and lower halves, correspondingly\.

</details>
<details>
<summary>#### The state of the art</summary>

These patterns are not widely known and programmers tend to mix them together, for better or for worse\. One is likely to encounter a heavily multithreaded big ball of mud where some threads serve user requests while others are dedicated to periodic service routines\.

Moreover, people [often call](../Part_6_Analytics/Ambiguous_patterns.md#reactor) any event\-driven service _Reactor_, causing confusion among those who distinguish between the three patterns\.

</details>
<details>
<summary>#### \(inexact\) \(Re\)Actor\-with\-Extractors \(phased processing\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Reactor with Extractors.png" alt="Reactor with Extractors" width=100% align="middle"/>

As a bonus, let’s review an [unconventional execution model](http://ithare.com/multi-coring-and-non-blocking-instead-of-multi-threading-with-a-script/3/) that fits game development or other kinds of simulation with many interacting objects\.

We have a long\-running system where each simulated object with a complex behavior depends on the objects around it\. Common wisdom proposes two ways to implement it:

- [_Actors_](https://doc.akka.io/libraries/akka-core/current/typed/guide/actors-intro.html) \(asynchronous messaging, reactive programming\) – each [_actor_](../Part_2_Basic_Metapatterns/Services.md#classlike-actors) \(simulated object\) runs single\-threaded and wakes up only to process incoming messages\. While processing a message, an actor may change its state and/or send messages to other actors\. The entire actor’s data is private and there are no synchronous calls between the actors\. The good thing is that actors are very efficient in highly parallel tasks as there are no locks in their code\. The bad thing is that actors have no way to synchronize their states: you can only request another actor to tell you about its state, and its response may become outdated even before you receive it\. Also, any complex logic that involves multiple actors is fragmented into many event handlers\.
- The opposite approach is to have the simulated objects access each other synchronously\. This allows for complex logic that depends on states of several objects but gets in trouble with changing the objects’ states from multiple threads: you need to protect them with those inefficient locks and you get those dreadful deadlocks as the outcome\.


Here we see two bad options to choose from\. However, it is the simulated nature of the system that saves the day: we can _stop the world to get off_\. The objects’ querying each other and their changing their states neither needs to happen at the same time nor obey the same rules\!

The simulation runs in steps\. Each step consists of two phases:

- _Query phase_ \(_extraction_\) is when the object states are immutable, thus the objects can communicate synchronously with no need for locks\. In this phase each object collects information from its surroundings \(other objects\), plans its actions and posts them as commands to its own message queue\. I suppose that objects may also send commands to each other in this phase\.
- _Command phase_ \(_reaction_\) is when each object executes its planned \(queued\) actions that change its state, but it cannot access other objects\.


Each phase lasts until every object in the system completes its tasks scheduled for that particular phase\. The phase toggle is supervised by a [_Scheduler_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) which runs the objects on all the available CPU cores\. The entire process resembles the [game of Mafia](https://en.wikipedia.org/wiki/Mafia_(party_game)) with public daily conversations and covert nightly actions\.

_\(Re\)Actor\-with\-Extractors_ is the perfect example of earning the benefits of two architectures without paying the penalties\. It utilizes both the lockless parallelism of _Actors_\-style [_shared\-nothing_](https://en.wikipedia.org/wiki/Shared-nothing_architecture) and the simplicity of synchronous access in [_shared\-memory_](https://en.wikipedia.org/wiki/Shared-memory_architecture) by alternating between those two modes through applying the [_CQRS principle_](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation) to the time dimension\.

</details>
### Evolutions

Every architecture has drawbacks and tends to evolve in a variety of ways to address them\. Below is a brief summary of common evolutions of _Monolith_ with more information available in [Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions)\.

<details>
<summary>#### Evolutions to Shards</summary>

One of the main drawbacks of monolithic architecture is its lack of scalability – a single running instance of your system may not be enough to serve all the clients no matter how many resources you add in\. If that is the case, you should consider [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) – _multiple instances_ of a _Monolith_\. There are following options:

- Self\-managed [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) – each instance owns a part of the system’s data and may communicate with all the other instances \(forming a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Mesh of Shards.png" alt="Monolith to Mesh of Shards" width=100% align="middle"/>

- _Shards_ with a [_Sharding Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) – each instance owns a part of the system’s data and relies on an external component to choose a shard for a client\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Isolated Shards with Load Balancer.png" alt="Monolith to Isolated Shards with Load Balancer" width=100% align="middle"/>

- A [_Pool_](../Part_2_Basic_Metapatterns/Shards.md#stateless-pool-instances-replicated-stateless-services-work-queue) of stateless instances with a [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) and a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) – any instance can process any request, but the database limits the throughput\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Stateless Shards with Shared DB.png" alt="Monolith to Stateless Shards with Shared DB" width=100% align="middle"/>

- A [_Stateful Instance_](../Part_2_Basic_Metapatterns/Shards.md#temporary-state-create-on-demand) per client with an external persistent storage – each instance owns the data related to its client and runs in a virtual environment \(i\.e\. web browser or an [_Actor Framework_](../Part_5_Implementation_Metapatterns/Microkernel.md#virtualizer-hypervisor-container-orchestrator-distributed-runtime)\)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Instance per Client.png" alt="Monolith to Instance per Client" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions to Layers</summary>

Another drawback of _Monolith_ is its… er… monolithism\. The entire application exposes a single set of qualities and all its parts \(if they ever emerge\) are deployed together\. However, life awards flexibility: parts of a system may benefit from being written in varying languages and styles, deployed with different frequency and amount of testing, sometimes to specific hardware or end users’ devices\. They may need to [vary in security and scalability](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution) as well\. Enter [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) – a subdivision by the _level of abstractness_:

- Most _Monoliths_ can be divided into 3 or 4 layers of different abstractness\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Layers.png" alt="Monolith to Layers" width=100% align="middle"/>

- It is common to see the database separated from the main application\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith add Database.png" alt="Monolith add Database" width=100% align="middle"/>

- [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) \(e\.g\. [_Firewall_](../Part_3_Extension_Metapatterns/Proxy.md#firewall-api-rate-limiter-api-throttling), [_Cache_](../Part_3_Extension_Metapatterns/Proxy.md#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache), [_Reverse Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway)\) are common additions to the system\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith add Proxy.png" alt="Monolith add Proxy" width=100% align="middle"/>

- An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) adds a layer of indirection to simplify the system’s external API\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith add Orchestrator.png" alt="Monolith add Orchestrator" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions to Services</summary>

The final major drawback of _Monolith_ is the cohesiveness of its code\. The rapid start of development with _Monolith_ begets a major obstacle as the project grows: every developer needs to know the entire codebase to be productive while changes made by individual developers overlap and may break each other\. Such distress is usually solved by dividing the project into modules along _subdomain boundaries_ \(which usually match [bounded contexts](https://martinfowler.com/bliki/BoundedContext.html)\)\. However, that requires much work, and good boundaries and APIs are hard to design\. Thus many organizations prefer a slower iterative transition\.

- A _Monolith_ can be split into [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) right away\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Services.png" alt="Monolith to Services" width=100% align="middle"/>

- A feature may be added or a weakly coupled part separated into a new service\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith Split Service.png" alt="Monolith Split Service" width=100% align="middle"/>

- Some domains allow for sequential data processing best described by [_Pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Pipeline.png" alt="Monolith to Pipeline" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions with Plugins</summary>

The last group of evolutions does not really change the monolithic nature of the application\. Instead, its goal is to improve the customizability of the _Monolith_:

- Vanilla [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) is the most direct approach which relies on replaceable bits of logic\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Plugins.png" alt="Monolith to Plugins" width=100% align="middle"/>

- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) is a subtype of _Plugins_ which is all about isolating the main code from any third\-party components it uses\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Hexagonal.png" alt="Monolith to Hexagonal" width=100% align="middle"/>

- [_Scripts_](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) is a kind of [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) – yet another subtype of _Plugins_ – which gives users of the system full control over its behavior\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith to Interpreter.png" alt="Monolith to Interpreter" width=100% align="middle"/>

</details>
### Summary

A _Monolith_ is an unstructured application\. It is the best architecture for rapid prototyping by a small team and it usually grants the best performance to costs ratio\. However, it does not scale, lacks any flexibility and becomes unmanageable as the amount of code grows\.

