## The heart of software architecture

As the visible world boils down to protons and neutrons which stick together in various combinations, so too does the entirety of software architecture as a field of endeavor grow from an interplay of _cohesion_ and _decoupling_\.

### Cohesers and decouplers

Any project carries many constraints \(_forces_\), some of which want for certain parts of its code to be kept together \(_cohesive_\) while others push to have them torn apart \(_decoupled_\)\. Their balance and the resulting optimal architecture is very fluid as each of the forces in action depends on the current circumstances, the project’s history and its expected evolution\.

<details>
<summary>#### Code structure and the level of pain</summary>

Let’s explore how a force influences the structure of a project\. Consider the _clarity of code_ which determines _development velocity_:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Pain.png" alt="Pain" width=100% align="middle"/>

When you have 10 lines of business logic, you are likely to write them down as a simple script\. Separating them into classes or deploying 5 services, each running 2 lines of code, is an overkill which would make the complexity of your infrastructure much higher than that of the task on hand\.

At 100 lines of code you are likely to be more comfortable with procedures or even classes to divide the code into, as keeping everything together starts to hurt\. You switch from the most cohesive implementation to another one, decoupled to an extent\. Though the latter is more complex at its core, it allows for less painful growth because it encompasses smaller components\.

A file of 5 000 lines is hard to read – you need to separate it into modules, each of which contains classes, which contain methods, which contain the code\. You are building yet another level of the hierarchy to keep the number of items in each piece \(lines in a method, methods in a class, classes in a module\) comfortably small\.

At about 100 000 lines you may start considering further separation of your project into services – as, you know, there are merge conflicts, or it takes a while to compile and test the whole codebase… anyway, at that point very few people comprehend the whole thing in detail, thus the benefits of having the entire codebase co\-located \([_monorepo_](https://en.wikipedia.org/wiki/Monorepo)\) are diminishing while new drawbacks emerge\.

</details>
<details>
<summary>#### Building a hierarchy</summary>

As we see from the example above, code clarity favors _cohesiveness_ \(everything together\) for smaller codebases but _decoupling_ \(parts separated with narrow interfaces\) for larger projects\. We can state that the direction the force under review \(clarity\) pushes us in depends on the project’s size\. That is not a unique case – many forces work this way, resulting in the famous [_Monolith_ vs _Microservices_ complexity diagram](https://martinfowler.com/bliki/MicroservicePremium.html)\.

Such a behavior is common for forces and, by the way, it is also the case with editing sorted data\. Array is the most efficient data structure for a small collection \(up to about 1 000 elements\) while anything larger requires a hash map or [B\-tree](https://en.wikipedia.org/wiki/B-tree) \(hierarchy of arrays\)\. Just as a database splits oversized arrays because they are too slow to edit, the human mind is inefficient with large collections of similar items and wants them to be restructured into a hierarchy\. When we look into a service, we see only the classes it contains\. When we examine a class, we check the list of its methods, not those of surrounding classes\. And when we open a method, we try to understand how its lines of code work together\. This is the way humans fight complexity – by selecting a segment at one level of abstraction and ignoring everything around\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Hierarchy.png" alt="Hierarchy" width=100% align="middle"/>

A hierarchy inherently adds some inconvenience – traversing levels of a B\-tree slows down operations, and a project with many files takes time to grasp – which is why we avoid deep hierarchies in smaller projects \(or datasets\) – but that is still a very low cost for having any individual component \(a method, class or module in a project; an array in a B\-tree\) stay reasonably small and simple thanks to the distribution of the overall complexity \(or data\) over the hierarchy\.

</details>
<details>
<summary>#### Bidirectional forces</summary>

Among the forces that prefer decomposing a project into segments of certain size are:

- _Clarity_ – as discussed above\.
- _Development velocity_ – programmers are [very productive](https://realmensch.org/2018/05/04/we-are-all-10x-developers/) when they know their code and don’t waste their time on communication\. Still, there is a productivity limit for a single person, and if you want your project to be developed faster than that, you need to divide it among several teams, sacrificing individual performance for brute force\.
- _Latency_ – it is poor for a distributed system, but is not much better for a large monolith that may deadlock\. Ideally, you should separate the latency\-critical part into a dedicated small component placed close to the input and output hardware\.
- _Throughput_ – on one hand, interservice communication is suboptimal because of the associated networking and serialization\. On the other hand, there is a limit for a single server’s performance as more powerful hardware is too expensive\. It is cheaper to install several commodity servers and accept a communication penalty than keep the entire system running on a single high\-end machine to avoid networking\.
- _Security_ – a single process is easier to audit and secure than a system of services\. However, as a service grows, it may develop multiple interfaces and assimilate many libraries\. Eventually, protecting that mishmash becomes much harder than creating a secure perimeter around a distributed system\.


</details>
<details>
<summary>#### Cohesers</summary>

Other forces predominantly push you towards merging all your code and data together:

- _Debuggability_ – it is hard to debug a distributed system\. You need to investigate logs and attach your debugger to several services which may be written in different programming languages\. Debugging a single process, even 10 MLoC in size, is almost always easier \(except when it is undocumented\)\.
- _Data consistency_ – when everything runs in a single thread, you don’t have to care about data races, lost packets, or [idempotence](https://dev.to/woovi/idempotence-what-is-and-how-to-implement-4bmc)\. The [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem) is on your side\.
- _Data analysis_ – it is hard to collect data from multiple sources\. You cannot use SQL joins\. However, at some point in the distant future, you may still reach the performance limit of your single database, in theory making data analysis a kind of bidirectional force\.


</details>
<details>
<summary>#### Decouplers</summary>

And there are forces that try to keep your code fragmented:

- _Variability_ – if your project needs to satisfy many [conflicting requirements](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#forces-asynchronicity-and-distribution), it is very hard to achieve that with a uniform codebase running in a single process\.
- _Location_ – you may need to run parts of your system on [its end users’ devices](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution), in [regional data centers](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition), or even on [specialized hardware](../Part_5_Implementation_Metapatterns/Microkernel.md#autosar-classic-platform)\.
- _Organizational structure_ – according to [Conway’s law](https://en.wikipedia.org/wiki/Conway%27s_law), forcing everyone to work on a shared component is among the top team performance killers, especially when time zone differences are involved\.


</details>
<details>
<summary>#### Expansion and contraction</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Lifecycle.png" alt="Lifecycle" width=100% align="middle"/>

As was [discussed previously](../Part_6_Analytics/Architecture_and_product_life_cycle.md#architecture-and-product-life-cycle), when you start a project by building a [PoC](https://en.wikipedia.org/wiki/Proof_of_concept#Software_development) or prototype, you have little code and need to move quickly\. Most of the _decouplers_ are not there and the _bidirectional forces_ favor cohesion, thus you don’t waste your time on extra interfaces or fine\-grained services\. You don’t have multiple teams to fall prey to Conway’s law\.

As soon as the prototype is approved, it’s time to prepare for iterative development of a project which nobody comprehends in advance\. Requirements will change many a time\. Libraries and frameworks may not work as expected\. External services may die or change\. Your team members may leave or, worse, be eager to try a newer technology\. You need all the flexibility in the world, and the flexibility comes through decoupling\. But you also rely on your speed to remain ahead of competitors, therefore you cannot go too far because decoupling is not free\. You try to imagine what may change in the future and prepare by isolating the would\-be affected parts with well\-defined interfaces\.

As your software matures, the flow of changes slows down and the business becomes more predictable or, rather, more familiar\. You observe that some of the interfaces which you’ve added have never been put to real use – they just make the project more complex – you pay for decoupling without earning its benefits\. Others have been found to be too restrictive and were removed\. Thus the system begins to contract, burning the flexibility it no longer needs while also growing in directions that were not originally expected\.

Finally, you move to the support phase\. The best programmers leave for more active projects\. Whoever replaces them does not know the code\. The remaining flexibility decomposes in favor of quick hackarounds\. What remains is an ugly cohesive [evolutionary\-shaped mess](http://www.laputan.org/mud/), created through generations of ad\-hoc patches\.

</details>
### Deconstructing patterns

Imagine a dungeon with dragons\. It is made of halls connected by tunnels\. Each hall is _cohesive_\. Tunnels are narrow interfaces that _decouple_ them\. A hall is amorphous – it can have any shape but it cannot open to another hall except through a tunnel – such are the rules of the game\. The tunnels both restrict the freedom of the halls and interconnect them\.

<details>
<summary>#### SOLID principles</summary>

If _cohesion_ and _decoupling_ dictate software architecture, they should surface in its principles\. Let’s take a look at [SOLID](https://en.wikipedia.org/wiki/SOLID):

- The _single responsibility principle_, also known as [_do one thing and do it well_](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well), is a general advice for keeping unrelated functionality decoupled\.
- The _open\-closed principle_ and _Liskov substitution principle_ decouple the logic of the parent class or the code that uses it, correspondingly, from the functionality of its subclasses\.
- The _interface segregation principle_ decouples independent parts of an object’s interface\.
- The _dependency inversion principle_ decouples an object’s users from its implementation\.


Please beware that each of those principles in and of themselves involves decoupling which is not free – your software may end up having too many moving parts and strict rules to remain easy to read and support\.

> When we choose between cohesion and decoupling, we choose between a single component and a pair of components connected through a constraint rule\. The more decoupling, the more components and rules we have to handle\. Sooner, rather than later, the number of individual components and rules will overwhelm any developer\.

</details>
<details>
<summary>#### Gang of Four patterns</summary>

Let’s now discuss something more practical, namely the \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] [patterns](https://en.wikipedia.org/wiki/Design_Patterns#Patterns_by_type) which seem to be ingenious but hacky ways for rearranging the roles in your code\. They override ordinary OOP rules, which is useful when you need extra flexibility\. For example, the _creational patterns_ interfere with the normally cohesive _select type – create – initialize – use_ sequence of operating an object\.

Some patterns provide a basic decoupling:

- _Adapter_ translates between two interacting components so that they may evolve independently\.
- _Observer_ decouples an event from the reactions it causes by registering handlers at runtime\.
- _Chain of Responsibility_ separates method invocation from method execution\. A client’s calling a method of an object runs the corresponding method of another object\.


Others break the functionality or data of a class into two or more parts, juggling them at runtime:

- _Proxy_ separates an object’s representation from its implementation, enabling lazy loading or remote access\.
- _Flyweight_ segregates an immutable data member of a class to save memory by merging multiple instances of identical data\.
- _Strategy_ and _Decorator_ decouple a dimension of an object’s functionality to allow runtime changes in or composition of the object's behavior, respectively\. 
- _State_ separates an object’s behavior into multiple classes based on the object’s state\.
- _Template Method_ decouples several aspects of a class’s behavior from its main algorithm and envelops variations of those aspects into subclasses\.
- _Bridge_ separates a high\-level hierarchy of classes from their low\-level implementation details which may comprise an orthogonal hierarchy\.
- _Memento_ decouples the lifetime of an object’s state from the object itself\.


On the other hand, a few patterns gather separate components together:

- _Command_ collects all the data required to call a method\.
- _Mediator_ is a cohesive implementation of multi\-object use cases\.
- _Composite_ and _Facade_ represent multiple objects as a cohesive entity\. A _Composite_ broadcasts a call to its interface to every object it contains while a _Facade_ [orchestrates](../Part_1_Foundations/Arranging_communication.md#orchestration) the wrapped subsystem\.
- _Abstract Factory_ and _Builder_ encapsulate _type selection_ and _initialization_ for several related hierarchies, so that the client code gets objects from a set of consistent types\. On top of that, a _Builder_ cross\-links the objects it creates into a cohesive subsystem, which is returned to the _builder_’s client as a whole\.


The remaining patterns pick an aspect or two of an object’s behavior and move them elsewhere:

- _Iterator_ moves the code for traversal of a container’s elements from the container’s clients into the container’s implementation, decoupling its clients from the iteration algorithm\.
- _Visitor_ collects actions that a client needs to perform on each kind of object in a hierarchy, decoupling them from the classes that constitute the hierarchy\.
- _Interpreter_ decouples client scenarios from the rest of the system by having them written in a dedicated language and run in a protected environment\.
- _Prototype_ binds the _type selection_ and _initialization_ together and decouples them from the object _creation_\.
- _Singleton_ binds the _creation_ and _initialization_ of a global object to every call of its methods\.
- _Factory Method_ decouples the _initialization_ from _type selection_ and hides both from the class’s users\.


As we see, every \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] pattern boils down to binding \(making _cohesive_\) and/or separating \(_decoupling_\) some kind of functionality or responsibilities\.

</details>
<details>
<summary>#### Architectural metapatterns</summary>

Finally, let’s close the book by iterating over the metapatterns and looking into their roots through the lens of unification and separation\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Basic.png" alt="Basic" width=100% align="middle"/>

Basic architectures:

- [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) keeps everything together for quick and dirty projects:
  - Total _cohesiveness_ results in low latency, cost\-efficient performance, and easy debugging\.
- [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards) slice a large\-scale application into multiple instances:
  - _Decoupling_ the instances enables scaling but sacrifices consistency of shared data\.
- [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) separate the high\-level code from low\-level implementation:
  - _Cohesion_ within a layer makes it easy to implement and debug\.
  - _Decoupled_ layers may vary in technologies and properties but are somewhat slower and hard to debug in\-depth\.
- [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) divide a complex system into subdomains:
  - _Cohesiveness_ of a service keeps it simple and efficient when it does not need to consult with other services\.
  - _Decoupling_ enables development of larger codebases by multiple specialized teams but global use cases become complicated\.
- [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) segregates data processing into self\-contained steps:
  - _Decoupling_ simplifies reassembling or expanding the system but increases its latency\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Extension.png" alt="Extension" width=100% align="middle"/>

Grouping related functionality:

- [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) separates the implementation of communication and/or instance management from the business logic:
  - The _cohesive_ communication layer is reliable and uniform, thus it is easy to learn\.
  - _Decoupling_ communication concerns from the business logic simplifies the latter\.
- [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) dissociates data from code, enabling [data\-centric programming](../Part_1_Foundations/Arranging_communication.md#shared-data):
  - _Cohesive_ data is consistent and easy to handle\.
  - _Decoupled_ business logic can be scaled or subdivided [independently](../Part_1_Foundations/Arranging_communication.md#procedural-datacentric-paradigm--shared-data) of the data\.
- [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) mediates between a system and its clients, taking care of one or more aspects of their communication:
  - A _cohesive_ edge component is easier to manage and secure\.
  - _Decoupling_ generic aspects simplifies business logic but usually increases latency\.
- [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) collects a multitude of complex use cases into a dedicated layer:
  - _Cohesive_ use cases are easy to comprehend and debug\.
  - _Decoupling_ use cases from domain logic allows for variation in technologies but increases latency and complicates in\-depth debugging\.
- [_Combined Component_](../Part_3_Extension_Metapatterns/Combined_Component.md#combined-component) blends two or three of the above layers:
  - _Cohesion_ improves performance but reduces flexibility\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Fragmented.png" alt="Fragmented" width=100% align="middle"/>

Decoupled systems:

- [_Layered Services_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services) first decouple the subdomains, and then the layers within each subdomain:
  - _Decoupled_ subdomains allow for multi\-team development and large codebases but complicate global use cases\. _Decoupled_ layers enable variation in technologies within a subdomain and [limit interdependencies](../Part_1_Foundations/Arranging_communication.md#mutual-orchestration) between subdomains to a single layer\.
- [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) divides data among multiple data stores:
  - _Decoupling_ improves performance through database specialization at the cost of consistency\.
- [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) dedicate one or two components \(a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) and/or [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) per each kind of client\.
  - _Decoupling_ allows for customization on a per\-client\-type basis but makes it hard to share functionality among the clients\.
- [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) first segregates a large system into layers, then subdivides each layer into services:
  - _Decoupling_ layers strangely enables reuse as any component of an upper layer can access every component below it\. _Decoupling_ services within the layers allows for multi\-team development\. Drawbacks include high latency, system complexity, and interdependencies\.
- [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) recursively separates general and specialized logic, tackling complexity:
  - _Cohesive_ general and subdomain\-specific business logic helps readability and debugging\.
  - _Decoupled_ layers and subdomains allow for modification and expansion of local functionality at the cost of performance\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Implementation.png" alt="Implementation" width=100% align="middle"/>

Component implementation:

- [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) separate customizable aspects of a system’s behavior:
  - _Decoupling_ several aspects of a system allows for it to be fine\-tuned but requires careful design and may lower performance\.
- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) isolates the business logic from its external dependencies:
  - _Decoupling_ protects from vendor lock\-in and supports automatic testing at the cost of lost optimization opportunities\.
- [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel) mediates between resource consumers and resource producers:
  - _Cohesive_ resource management optimizes resource usage\.
  - _Decoupling_ allows for seamless replacement of resource providers\.
- [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) aggregates distributed components into a virtual layer:
  - Virtual _cohesion_ hides the complexity of distributed communication from client code\.
  - Actual _decoupling_ \(distribution\) of the nodes enables scaling and fault tolerance\.


</details>
### Choose your own architecture

Now that we’ve seen patterns decomposed into decoupling and cohesion, we can try reconstructing architecture based on your project’s needs\.

<details>
<summary>#### Project size</summary>

The project’s expected size is among the main determinants of the project’s architecture as both overgrown components and excessive fragmentation handicap development and maintenance\. A moderate number of components of moderate size is the desired zone of comfort\.

Therefore, a one day task will likely be [_monolithic_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), a man\-month of work needs [_layering_](../Part_2_Basic_Metapatterns/Layers.md#layers) while anything larger calls for at least partial separation into _subdomain [modules_](../Part_2_Basic_Metapatterns/Services.md#synchronous-modules-modular-monolith-modulith) or [_services_](../Part_2_Basic_Metapatterns/Services.md#distributed-services-servicebased-architecture-spacebased-architecture-microservices)\. Very large projects may require further subdivision into [_Service\-Oriented Architecture_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) \(_SOA_\) or [_Cell\-Based Architecture_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#indepth-hierarchy-cellbased-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) \(a kind of [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Size-1.png" alt="Size-1" width=100% align="middle"/>

Any inherent decoupling within your domain is another factor to consider in the initial design\. For example, the layer with domain logic is very likely to contain independent subdomains which naturally make modules or services at next to no development or runtime cost\. Likewise, [_Top\-Down Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc) is a good fit for a hierarchical domain\. A domain that builds around stepwise processing of data or events may be modeled as a [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), which is a very flexible architectural style\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Size-2.png" alt="Size-2" width=100% align="middle"/>

The number of teams you start the project with is also important\. For the teams to be as efficient as possible you want them to be almost independent\. As every team gets ownership of one or two components, you must assure that the architecture has enough modules or services for the teams to specialize, because anything shared will likely become a bottleneck\. For example, you can hardly employ more than 3 teams with a [_layered architecture_](../Part_2_Basic_Metapatterns/Layers.md#layers) as there are only so many layers in any system\. Thus, having a large number of teams strongly hints at [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), [_SOA_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa), or [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\.

If not all the teams are available from day one, it is still preferable to initially set up component boundaries for the prospective number of teams because subdividing an already implemented component is a terrible experience\. However, it may be [easier and safer](https://martinfowler.com/bliki/MonolithFirst.html) for now to leave all the components running within a single process \(as [_modules_](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors)\) to avoid the overhead of going distributed and have less trouble moving pieces of code around as needed \(as new requirements often make a joke of your original design\)\. You should be able to make _modules_ into [_services_](../Part_2_Basic_Metapatterns/Services.md#distributed-services-servicebased-architecture-spacebased-architecture-microservices) through moderate effort once that becomes an imperative\.

</details>
<details>
<summary>#### Domain features</summary>

We’ve already seen above that hierarchical or pipelined domains enable the use of corresponding architectures\. There is more to it\.

Sometimes you expect to have many complex use cases which cannot be matched to your subdomains because every scenario involves multiple components, thus spreading over the entire system\. You would usually collect the global use cases into a dedicated component – an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\. And if the _Orchestrator_ grows out of control, it is [subdivided](../Part_3_Extension_Metapatterns/Orchestrator.md#variants-by-structure-can-be-combined) into layers or services\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Features-1.png" alt="Features-1" width=100% align="middle"/>

Other systems are built around data\. You cannot split it into private databases because almost every service needs access to the whole which necessitates a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), or the highly performant [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Features-2.png" alt="Features-2" width=100% align="middle"/>

Once you go distributed, you will likely employ a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) to centralize communication between your services\. And you will have various [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), such as a [_Firewall_](../Part_3_Extension_Metapatterns/Proxy.md#firewall-api-rate-limiter-api-throttling), a [_Reverse Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), and a [_Response Cache_](../Part_3_Extension_Metapatterns/Proxy.md#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache)\. You may even deploy a _Proxy_ per kind of client if the clients vary in protocols, resulting in [_Backends for Frontends_](../Part_4_Fragmented_Metapatterns/Backends_for_Frontends_BFF_.md#backends-for-frontends-bff) \(_BFF_\)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Features-3.png" alt="Features-3" width=100% align="middle"/>

</details>
<details>
<summary>#### Runtime performance</summary>

Moreover, there are non\-functional requirements, such as performance and fault tolerance\.

High throughput is achieved by [_sharding_](../Part_2_Basic_Metapatterns/Shards.md#persistent-slice-sharding-shards-partitions-cells-amazon-definition) or [_replicating_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) your business logic or even your data\. Sharding also helps process huge datasets while replication improves fault tolerance\. [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Combined_Component.md#middleware-of-spacebased-architecture) replicates the entire dataset in memory for faster access\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Performance-1.png" alt="Performance-1" width=100% align="middle"/>

Alternatively, you may use several specialized databases \([_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence)\) or redesign a highly loaded part of your system as a self\-scaling [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Performance-2.png" alt="Performance-2" width=100% align="middle"/>

Scalability under uneven load is achieved through [_Function as a Service_](../Part_2_Basic_Metapatterns/Services.md#single-function-faas-nanoservices) \(_Nanoservices_\), [_Service\-Mesh_](../Part_3_Extension_Metapatterns/Combined_Component.md#service-mesh)\-based [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) and, to a greater extent, [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Performance-3.png" alt="Performance-3" width=100% align="middle"/>

Fault tolerance requires you to have [_replicas_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica) of every component, including databases, ideally over multiple data centers\. If you are not that rich, be content with [_Actors_](../Part_2_Basic_Metapatterns/Services.md#actors) or [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Performance-4.png" alt="Performance-4" width=100% align="middle"/>

Low latency makes you place simplified first response logic close to your input, leading to:

- [_Model\-View\-Presenter_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewpresenter-mvp-modelviewadapter-mva-modelviewviewmodel-mvvm-model-1-mvc1-documentview) or [_Model\-View\-Controller_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) pattern families for user interaction\.
- [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) with [_strategy injection_](../Part_2_Basic_Metapatterns/Layers.md#performance) for single hardware input\.
- A [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) for distributed [_control_](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) systems such as [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Performance-5.png" alt="Performance-5" width=100% align="middle"/>

</details>
<details>
<summary>#### Flexibility</summary>

If your product needs customization, you go for [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\.

If it is to survive for a decade, you need [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) to be able to swap vendors\.

If you mediate between resource or service providers and consumers, you build a [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png" alt="Flexibility-1" width=100% align="middle"/>

When your teams develop services and you want them to be [less interdependent](../Part_6_Analytics/Comparison_of_architectural_patterns.md#indirection-in-commands-and-queries), you insert an [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), [_Open Host Service_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), or [_CQRS View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) between them\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png" alt="Flexibility-2" width=100% align="middle"/>

When you have built a large system and really need that thorough data analytics, consider implementing a [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Data Mesh.png" alt="Data Mesh" width=100% align="middle"/>

</details>
<details>
<summary>#### Every domain is unique</summary>

No one\-size\-fits\-all\. Embedded projects or single\-player games don’t have databases and run in a single process\. High Frequency Trading bypasses the OS kernel to save microseconds\. _Middleware_ and distributed databases care about quorum and leader election\. Huge\-scale data processing must account for [bit flips](https://en.wikipedia.org/wiki/Soft_error)\. A medical device should never crash\. Banks store their history forever for external audits\.

There is no universal architecture\. No silver bullet pattern\. Patterns are mere tools\. Know your tools and choose wisely\.

</details>
<details>
<summary>#### So it goes</summary>

Software architecture lies lifeless in my hands, devoid of its magical colors, _like the dead iguana_\.

</details>
