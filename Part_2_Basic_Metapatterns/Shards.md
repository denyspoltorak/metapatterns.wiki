## Shards

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Shards.png" alt="Shards" width=100% align="middle"/>

_Attack of the clones\._ Solve scalability in the most straightforward manner\.

<ins>Known as:</ins> Shards, Instances, Replicas \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\.

<ins>Variants:</ins> 

By isolation:

- Multithreading,
- Multiple processes,
- Distributed instances\.


By state:

- Persistent slice: [Sharding](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding) / Shards \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Partitions \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] / Cells \([Amazon definition](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html)\),
- Persistent copy: Replica \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\],
- Stateless: Pool \[[POSA3](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa2)\] / Instances / Replicated Stateless Services \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Work Queue \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\],
- Temporary state: Create on Demand\.


<ins>Structure:</ins> A set of functionally identical subsystems with little or no intercommunication\.

<ins>Type:</ins> Implementation\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Good scalability | It’s hard to synchronize the system’s state |
| Good performance |  |


<ins>References:</ins> \[[POSA3](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa2)\] is dedicated to pooling and resource management; \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] reviews _Shards_, _Replicas_ and _Stateless Instances_; \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] covers sharding and synchronization of _Replicas_ in depth; Amazon promotes full\-system sharding as [_Cell\-Based Architecture_](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html)\.

_Shards_ are multiple and, in most cases, independent instances of a component or subsystem which the pattern is applied to\. They provide scalability, often redundancy and sometimes locality, at the cost of slicing or duplicating the component’s state \(writable data\), which obviously does not affect inherently stateless components\. Most of this pattern’s specific evolutions look for a way to coordinate shards at the logic or data level\.

> There is a sibling metapattern, [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh), in which instances of a component closely communicate among themselves\. The difference between the patterns lies in the strength of interactions: while each _shard_ exists primarily to serve its clients, a _Mesh node_’s priority is preserving the _Mesh_ itself from falling prey to entropy, making the _Mesh_ into a reliable distributed \(virtual\) layer\. Some systems, such as distributed databases, hold the middle ground – their shards or nodes both intercommunicate intensely and execute a variety of client requests\. 

<details>
<summary>#### Performance</summary>

A _shard_ retains the performance of the original subsystem \(a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) in the simplest case\) as long as it runs independently\. Any task that involves intershard communication has its performance degraded by data serialization and network latency\. And as soon as multiple shards need to synchronize their states you find yourself on the horns of a dilemma: damage data consistency through write conflicts or kill performance with distributed transactions \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Shards.png" alt="Shards" width=100% align="middle"/>

A [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) \(or its derivation, the [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache)\) is a common solution to let multiple shards access the same dataset\. However, it does not solve the performance vs consistency conflict \(which is rooted in the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)\) but only encapsulates its complexity inside a ready\-made third\-party component, making your life easier\.

</details>
<details>
<summary>#### Dependencies</summary>

You may need to make sure that all the shards are instances of the same version of your software or at least that their interfaces and contracts are backward\- and [forward\-compatible](https://en.wikipedia.org/wiki/Forward_compatibility)\.

</details>
<details>
<summary>#### Applicability</summary>

A _sharded_ system features properties of a pattern it replicates \(a single\-component [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), local [_layered_](../Part_2_Basic_Metapatterns/Layers.md#layers) application or distributed [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\)\. Its peculiarities that originate with the _Shards’_ scalability, are listed below\.

_Shards_ are <ins>good</ins> for:

- _High or variable load\._ You need to scale your service up \(and sometimes down\)\. With _Shards_ you are not limited to a single server’s CPU and memory\.
- _Survival of hardware failures\._ A bad HDD or failing RAM does not affect your business if there is another running instance of your application\. Still, make sure that your [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) and Internet connection are replicated as well\.
- _Improving worst case latency_\. If your service suffers from latency spikes, you can run a few replicas of it in parallel, broadcasting every user request to all of them, and returning the fastest response\. Adding a single replica turns your p90 into [p99](https://dzone.com/articles/mastering-latency-with-p90-p99-and-mean-response-t)\.
- _Improving locality\._ A world\-wide business optimizes latency and costs by deploying an instance of its software to a local data center in every region of interest \(or even to its clients’ browsers\)\!
- [_Canary Release_](https://martinfowler.com/bliki/CanaryRelease.html)\. It is possible to deploy an instance of your application featuring new code along with the old, stable instances\. That tests the update in production\.


_Shards’_ <ins>weak point</ins> is:

- _Shared data\._ If multiple instances of your application need to modify the same dataset, that means that none of them properly owns the data, thus you have to rely on an external component \(a _data layer_, implying [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) and [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) or another kind of [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\)\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Shards.png" alt="Shards" width=100% align="middle"/>

_Shards_:

- Applies to a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or any kind of subsystem\.
- Can be extended with [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy) or [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\.
- Is the foundation for [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\.


</details>
### Variants by isolation

There are intermediate steps between a single\-threaded component and distributed _Shards_ which gradually augment the pros and cons of having multiple instances of a subsystem:

<details>
<summary>#### Multithreading</summary>

The first and very common advance towards scaling a component is running multiple execution threads\. That attempts to utilize all the available CPU cores or memory bandwidth but [requires](http://ithare.com/multi-threading-at-business-logic-level-is-considered-harmful/) protecting the data from simultaneous access by several threads, which in turn may cause deadlocks\. 

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| <span style="color:green">Limited scalability</span> | <span style="color:red">More complex data access</span> |


</details>
<details>
<summary>#### Multiple processes</summary>

The next stage is running several \(usually single\-threaded\) instances of the component on the same system\. If one of them crashes, others survive\. However, sharing data among them and debugging multi\-instance scenarios becomes non\-trivial\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Limited scalability | <span style="color:red">Non\-trivial</span> shared data access |
| <span style="color:green">Software fault isolation</span> | <span style="color:red">Troublesome multi\-instance debugging</span> |


</details>
<details>
<summary>#### Distributed instances</summary>

Finally, instances of the subsystem may be distributed over a network to achieve nearly unlimited scalability and fault tolerance by [sacrificing](https://en.wikipedia.org/wiki/CAP_theorem) the consistency of the whole system’s state\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| <span style="color:green">Full</span> scalability | <span style="color:red">No</span> shared data access |
| <span style="color:green">Full</span> fault isolation | <span style="color:red">Hard</span> multi\-instance debugging |
|  | <span style="color:red">No good way to synchronize state of the instances</span> |


</details>
### Variants by state

Sharding can often be transparently applied to individual components of [data processing](../Part_1_Foundations/Four_kinds_of_software.md#streaming-continuous-raw-data-input) systems\. That does not hold for [control systems](../Part_1_Foundations/Four_kinds_of_software.md#control-realtime-hardware-input) which need centralized decisions based on the modeled system’s state, which must be accessible as a whole, thus the main business logic that owns the model \(last known state of the system\) cannot be sharded\.

Many kinds of _Shards_ require an external coordinating module \([_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler)\) to assign tasks to the individual instances\. In some cases the coordinator may be implicit, e\.g\. an OS socket or scheduler\. In others it may be replicated and co\-located with each client \(as an [_Ambassador_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-client-side-ambassador) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\)\.

Shards usually don’t communicate with each other directly\. The common exception is [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh) which includes distributed databases and [_actor_](../Part_5_Implementation_Metapatterns/Mesh.md#actors) systems that explicitly rely on communication between the instances\.

There are several subtypes of sharding that differ in the way they handle state:

<details>
<summary>#### Persistent slice: Sharding, Shards, Partitions, Cells \(Amazon definition\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Shards - Sharding.png" alt="Shards - Sharding" width=100% align="middle"/>

_Shards_ \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] own the non\-overlapping parts of the system’s state\. For example, a sharded phonebook \(or DNS\) would use one shard for all contacts with initial “A”, another shard for contacts with initial “B” and so on \(in reality they use hashes \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\)\. A large wiki or forum may run several servers, each storing a subset of the articles\. This is proper [_sharding_](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding), which is also called _partitioning_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] in the world of databases\.

> Names are not evenly distributed among letters\. Many names start with A but few start with Q\. If we use the first letter of a user’s name to assign them to a shard, the shard that serves users whose names start with A will be much more loaded than the one responsible for the letter Q\. Therefore, real\-world systems rely on _hashing_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] – calculation of a _checksum_ of the user’s name which yields a seemingly random number\. Then we divide the checksum by the total number of shards we have and use the remainder as the id of the shard that has the user’s data\. For example, CRC16\(“Bender”\) = 52722\. If we have 10 shards, Bender goes to \(52722 % 10 = 2\) the 3rd one\. 

_Cells_, according to the [Amazon terminology](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html), are copies of a whole system deployed to several data centers, each serving local users\. The locality improves latency and saves on Internet traffic while having multiple instances of the system up and running provides availability\. The downside of this approach is its complexity and amount of global traffic needed to keep the _Cells_ in sync\.

It usually takes a stand\-alone [_Sharding Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] – a kind of _Load Balancer_ – to route client’s requests to the shard that owns its data\. However, there are other options \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]:

- The _Sharding Proxy_ may be deployed as a client\-side [_Ambassador_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-client-side-ambassador) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] to avoid the extra network hop\. This approach requires a means for keeping the _Ambassadors_ up\-to\-date with your system’s code\.
- You can publish your _sharding function_ \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] and the number of shards in your public API to let your clients choose which shard to access without your help\. That may work for internal clients implemented by your or neighbor team\.
- Finally, each shard may be able to forward client requests to any other shard – making each shard into a _Sharding Proxy_ and an entry point into the resulting [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh)\. If your client accesses a wrong shard, the request is still served, though a little slower, through being forwarded between the shards \[[DDIA](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.p626y6ti2z8d)\]\.


_Sharding_ solves scaling of an application both in regard to the number of its clients and to the size of its data\. However, it works well only if each client’s data is independent from other clients\. Moreover, if one of the shards crashes, the information it owns becomes unavailable unless _replication_ \(see below\) has been set up as well\.

</details>
<details>
<summary>#### Persistent copy: Replica</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Shards - Replica.png" alt="Shards - Replica" width=100% align="middle"/>

_Replicas_ \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] are identical copies of a stateful \(sub\)system\. Replication improves the system’s throughput \(as each replica serves client requests\) and its stability \(as a fault in one replica does not affect others which may quickly take up the failed replica’s clients\)\. Replicas may also be used to improve tail latency through [_Request Hedging_](https://grpc.io/docs/guides/request-hedging/): each request is sent to several replicas in parallel and you use the first response which you receive\. Mission\-critical hardware [runs three copies](https://en.wikipedia.org/wiki/Triple_modular_redundancy) and relies on majority voting for computation results\.

The hard part comes from the need to keep the replicas’ data in sync\. The ordinary way is to let the replicas talk to each other on each data update\. If the communication is synchronous that may greatly slow down the processing of requests, while if it is asynchronous the system suffers data conflicts when multiple clients change the same value simultaneously\. Synchronization code is quite complex, thus you will likely use a ready\-made [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture) framework instead of writing one of your own\.

Another option found in the field is keeping the replicas only loosely identical\. That happens when isolated cache servers make a [_Caching Layer_](../Part_3_Extension_Metapatterns/Proxy.md#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache) \[[DDS](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#bookmark=kix.u73du0jufm8a)\]\. As clients tend to send similar requests, the data inside cache is more or less the same by the law or large numbers\.

And if your traffic is read\-heavy, you may turn to [_Polyglot Persistence_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#polyglot-persistence) by segregating your replicas into the roles of a fully\-functional _leader_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] and [derived, read\-only _followers_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#readonly-replica)\. The followers serve only the read requests while the leader processes the write requests which make it update its data and broadcast the changes to all its followers\. And if the leader dies, one of its followers is elected to become a new leader\. As a refinement of this idea, the code of the service itself may be separated into write \(_command_\) and read \(_query_\) services \([_Command Query Responsibility Segregation_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs) aka _CQRS_\)\.

Finally, you can mix sharding and replication to make sure that the data of each shard is replicated, either in whole among identical components \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] or piecemeal all over the system \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\. That achieves fault tolerance for volumes of data too large to store unsharded\.

</details>
<details>
<summary>#### Stateless: Pool, Instances, Replicated Stateless Services, Work Queue</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Shards - Pool.png" alt="Shards - Pool" width=100% align="middle"/>

A predefined number \(_pool_ \[[POSA3](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa2)\]\) of instances \(_workers_\) is created during the initialization of the system \(_Work Queue_ \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\)\. When the system receives a task, a [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) assigns it to one of the idle instances from the pool\. As soon as the instance finishes processing its task it returns to the pool\. The instances don’t store any state while idle, thus they are also called _Replicated Stateless Services_ \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\. A well\-known example of this pattern is [FastCGI](https://en.wikipedia.org/wiki/FastCGI)\.

This approach allows for rapid allocation of a worker to any incoming task, but it uses a lot of resources even when there are no requests to serve and the system may still be overwhelmed at peak load\. Moreover, a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-database-integration-database-data-domain-database-of-servicebased-architecture) is usually involved for the sake of persistent storage, limiting the pattern’s scalability\.

Many cloud services implement dynamic pools, the number of instances growing and shrinking according to the overall load: if all the current instances are busy serving user requests, new instances are created and added to the pool\. If some of the instances are idle for a while, they are destroyed\. Dynamic pooling is often implemented through [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh), as in [_Microservices_](../Part_5_Implementation_Metapatterns/Mesh.md#service-mesh) or [_Space\-Based Architecture_](../Part_5_Implementation_Metapatterns/Mesh.md#spacebased-architecture)\.

</details>
<details>
<summary>#### Temporary state: Create on Demand</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Shards - Create on Demand.png" alt="Shards - Create on Demand" width=100% align="middle"/>

An instance is created for serving an incoming request and is destroyed when the request processing is finished\. Upon creation it is initialized with all the client\-related data to be able to interact with the client without much help from the backend\. Examples include running web applications in clients’ browsers and client\-dedicated [_actors_](../Part_2_Basic_Metapatterns/Services.md#classlike-actors) in backends of instant messengers\.

This approach provides perfect elasticity and flexibility of deployment at the cost of slower session establishment and it usually relies on an external shared layer for persistence: instances of a frontend are initialized from and send their updates to a backend which itself uses a database\.

</details>
### Evolutions

There are two kinds of evolutions for _Shards_: those intrinsic to the component sharded and those specific to the _Shards_ pattern\. All of them are summarized below while [Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions) provides more details on the second kind\.

<details>
<summary>#### Evolutions of a sharded monolith</summary>

When _Shards_ are applied to a single component, which is a [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), the resulting \(sub\)system follows most of the [evolutions of _Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#evolutions):

- [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) allow for the parts of the system to differ in _qualities_ \([_forces_](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#conflicting-forces)\) and [deployment](../Part_1_Foundations/Forces_asynchronicity_and_distribution.md#distribution)\. Various third\-party components can be integrated and the code becomes better structured\.
- [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) or [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) help to distribute the work among multiple teams and may decrease the project’s complexity if the division yields loosely coupled components\.
- [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) and its subtypes, namely [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) and [_Scripts_](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl), make the system more adaptable\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards - General.png" alt="Shards - General" width=100% align="middle"/>

There is a benefit of such transformations which is important in the context of _Shards_: in many cases the resulting components can be scaled independently, arranging for a better resource utilization by the system \(when compared to scaling a _Monolith_\)\. However, scaling individual services usually requires a [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) or [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) to distribute requests over the scaled instances\.

</details>
<details>
<summary>#### Evolutions that share data</summary>

The issue peculiar to _Shards_ is that of coordinating deployed instances, especially if their data becomes coupled\. The most direct solution is to let the instances access the shared data:

- If the whole dataset needs to be shared, it can be split into a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) layer\. 


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards to Shared DB.png" alt="Shards to Shared DB" width=100% align="middle"/>

- If data collisions are tolerated, [_Space\-Based Architecture_](../Part_3_Extension_Metapatterns/Shared_Repository.md#data-grid-of-spacebased-architecture-sba-replicated-cache-distributed-cache) promises low latency and dynamic scalability\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards to Space-Based Architecture.png" alt="Shards to Space-Based Architecture" width=100% align="middle"/>

- If a part of the system’s data becomes coupled, only that part can be moved to a _Shared Repository_, making each instance manage [two stores of data: private and shared](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#private-and-shared-databases)\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards add Shared DB.png" alt="Shards add Shared DB" width=100% align="middle"/>

- Another possible option is to split a [service](../Part_2_Basic_Metapatterns/Services.md#services) that owns the coupled data and is always deployed as a single instance\. The remaining parts of the system become coupled to that service, not to each other\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards split Shared Service.png" alt="Shards split Shared Service" width=100% align="middle"/>

</details>
<details>
<summary>#### Evolutions that share logic</summary>

Other cases are better solved by extracting the logic that manipulates multiple shards:

- Splitting a [service](../Part_2_Basic_Metapatterns/Services.md#services) \(as discussed above\) yields a component that represents both shared data and shared logic\.
- Adding a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) lets the shards communicate with each other without maintaining direct connections\. It also may do housekeeping: error recovery, replication, and scaling\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards add Middleware.png" alt="Shards add Middleware" width=100% align="middle"/>

- A [_Sharding Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) hides the shards from the system’s clients\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards add Load Balancer.png" alt="Shards add Load Balancer" width=100% align="middle"/>

- An [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) calls multiple shards to serve a user request\. That relieves the shards of the need to coordinate their states and actions by themselves\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards use Orchestrator.png" alt="Shards use Orchestrator" width=100% align="middle"/>

</details>
### Summary

_Shards_ are multiple instances of a component or subsystem which is thus made scalable and more fault tolerant\. _Sharding_ does not change the nature of the component it applies to and it usually relies on a [_Load Balancer_](../Part_3_Extension_Metapatterns/Proxy.md#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) or [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) to manage the instances it spawns\. Its main weakness appears when the _shards_ need to intercommunicate, often to the end of synchronizing their data\.

