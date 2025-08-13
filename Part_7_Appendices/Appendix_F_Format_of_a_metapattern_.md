## Appendix F\. Format of a metapattern\.

The descriptions of most metapatterns follow the same format:

<details>
<summary>#### Diagram</summary>

The structural diagram \(in _abstractness\-subdomain\-sharding_ [coordinates](../Metapatterns.md#the-system-of-coordinates)\) of a typical application of the metapattern\. Please note that in practice the number and types of components and their interactions may vary:

- Even though most diagrams show 3 _layers_ or _services_, there are many 2\-layered or 4\-layered systems, while the number of services may often be greater than 10\.
- [_Extension metapatterns_](../Part_6_Analytics/Real_world_inspirations_for_architectural_patterns.md#extension-metapatterns) add a _layer_ \(or a _layer of services_\) to an existing system, which is shown as [_Services_](../Part_2_Basic_Metapatterns/Services.md#services), but may instead comprise [_Shards_](../Part_2_Basic_Metapatterns/Shards.md#shards), [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or even a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith)\.
- Subtypes of [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) or [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) differ in their topologies\. Only one is shown\.
- Components of metapatterns may communicate in various ways that include in\-process calls, RPC, asynchronous messaging or streams\. Only one of them is shown\. Optional communication pathways may appear as dashed arrows\.


Most diagrams feature the following colors:

- _Use cases_ \(aka integration, orchestration, workflow or application logic\) are shown in green\. Those are high\-level scenarios executed by user actions or signals from hardware which keep the system acting as a whole\. Use cases are _what_ your software does\.
- _Domain logic_ \(business rules\), shown in blue, is the set of algorithms that models the real\-world system your software describes\. It is _how_ your system solves its tasks\.
- _Generic code_ is white\. It stands for tools and libraries unrelated to your business\. Examples include communication protocols, data compression and common maths\.
- _Data_ is gray\. It includes business\-critical in\-memory state \(e\.g\. user’s session\) and persistent storage \(in a database or files\)\.


_Use cases_ and _domain logic_ comprise _business logic_ \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\] – the code that makes your software different from whatever else is on the market\. It is this part of the system which your customers pay for, and it usually is much larger than the other parts, which makes business logic the primary focus of development\.

In [_choreographed_](../Part_1_Foundations/Arranging_communication.md#choreography) systems use cases are defined by the web of communication channels instead of code inside the system’s components\. That is represented by green arrows and overall lack of green areas on corresponding diagrams\.

</details>
<details>
<summary>#### Abstract</summary>

_Motto_ and the design goal\.

<ins>Known as:</ins> the list of aliases for the general metapattern\.

<ins>Aspects:</ins> an optional list of roles the subject component may have\.

<ins>Variants</ins> or <ins>examples:</ins> one or more lists of notable variations in, patterns or common architectures that derive from or implement the subject metapattern\.

<ins>Structure:</ins> a short description of the structure of the metapattern\.

<ins>Type:</ins> Root, main, extension or implementation\.

- The _root_ of all the metapatterns is [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), as any system both looks monolithic to its clients and comes about through division of the continuous \(monolithic\) design space\.
- Main metapatterns \([_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers), [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) and few others derived from them\) stay at the _core_ of any architecture\.
- An _extension_ adds components to an architecture, built around a main metapattern, to modify its properties\.
- An _implementation_ metapattern shows the internal structure of a component which is usually treated as monolithic\.


A short _table of benefits and drawbacks_\.

<ins>References:</ins> select articles and books that describe the topic\.

After that, follow two or three paragraphs of facts and ideas about the metapattern \.

</details>
<details>
<summary>#### Performance</summary>

This section discusses the performance of the subject metapattern in scenarios which vary in their extent: simple requests or events that relate to a single subsystem are usually processed much faster than those that touch multiple components\.

There are two kinds of performance: latency and throughput\. Low latency is possible only if few components are involved because inter\-component communication, especially in distributed systems, increases latency\. Contrariwise, throughput depends on the number of components that work in parallel, thus it scales together with the system\.

This section may also discuss optimization techniques that apply to the metapattern\.

</details>
<details>
<summary>#### Dependencies</summary>

Some components of the metapattern depend on other components\. If a component changes, everything that depends on it may need to be re\-tested with the updated version\. If a component’s interface changes, all the components that depend on it must be updated\. Therefore, components that evolve quickly should depend on others, not the other way around\.

Some patterns, like [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture), use [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) to break dependencies\. An _Adapter_ depends on components on both sides of itself, making those components independent of each other\. The _Adapters_ are small enough to update quickly and may easily be replaced with stubs for testing or running a component in isolation\.

</details>
<details>
<summary>#### Applicability</summary>

Here follows a list of types of projects which may benefit from applying the architecture under review, and another list of those which it is more likely to hurt\.

</details>
<details>
<summary>#### Relations</summary>

These are shown through an optional sequence of diagrams, showing the \(_extension_ or _implementation_\) metapattern applied to various kinds of architectures, followed by a list of relations between the current and other metapatterns\.

</details>
<details>
<summary>#### Variants and examples</summary>

A metapattern usually unites many variations of several patterns\. Here we may have a section per dimension of variability and a section for well\-known examples of the pattern\.

On some occasions I had to include several variants that do not properly belong to the metapattern under review, just to avoid confusion with terminology and point the reader to a right chapter\. For example, [_Modular Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#misapplied-modular-monolith-modulith) has a module per subdomain, thus it belongs to [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) rather than [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith)\. Still, when the chapter on _Monolith_ was not mentioning it, I was blamed for misunderstanding the monolithic architecture\. Such patterns are marked as \(misapplied\) or \(inexact\)\.

I tried to show the difference between synonymous names for every variant or example whenever I could identify one\.

</details>
<details>
<summary>#### Evolutions</summary>

This covers a brief summary of possible changes to the architecture under review\. Each change leads to a new architecture which usually matches another metapattern\.

[Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions) discusses many evolutions in greater detail:

- A diagram that shows the original and resulting structure\.
- The list of patterns, present in the resulting architecture\. More general forms of each pattern are given in parentheses, i\.e\. Pattern \(Metapattern \(Parent Metapattern\)\)\.
- The goal\(s\) of the transition\.
- The prerequisites that enable the change\.
- A short description of the change and the resulting system\.
- Lists of pros and cons of the evolution\.
- An optional list of metapatterns that the resulting system may evolve into and their benefits in the context of the current evolution\.


</details>
