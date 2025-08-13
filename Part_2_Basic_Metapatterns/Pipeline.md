## Pipeline

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Pipeline.png" alt="Pipeline" width=100% align="middle"/>

_Never return\._ Push your data through a chain of processors\.

<ins>Known as:</ins> Pipeline \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\]\.

<ins>Variants:</ins>

By scheduling:

- Stream processing \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] / Nearline system \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\],
- Batch processing \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / Offline system \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\.


Examples:

- Pipes and Filters \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] / Workflow System \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia), [DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\], 
- Choreographed \(Broker Topology\) Event\-Driven Architecture \(EDA\) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [Event Collaboration](https://martinfowler.com/eaaDev/EventCollaboration.html) \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\],
- [Data Mesh](https://martinfowler.com/articles/data-mesh-principles.html) \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof), [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\],
- [Function as a Service](https://en.wikipedia.org/wiki/Function_as_a_service) \(FaaS\) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] / [Nanoservices](https://increment.com/software-architecture/the-rise-of-nanoservices/) \(pipelined\)\.


<ins>Structure:</ins> A component per step of data processing\.

<ins>Type:</ins> Main\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| It is very easy to add or replace components | Becomes too complex when the number of scenarios grows |
| Multiple development teams and technologies | Poor latency |
| Good scalability | Significant communication overhead |
| The components can be reused | Error handling may be non\-trivial |
| The components can be tested in isolation |  |


<ins>References:</ins> _Pipes and Filters_ are defined in \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] and are the foundation for part 3 \(Derived Data\) of \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\. \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] has an overview of all kinds of _Pipelines_ in general while \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\] has a chapter on _Event\-Driven Architecture_\. \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] is dedicated to _Event\-Driven Architecture_\. The \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] chapter on _Data Mesh_ was written by the pattern’s author\. \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] is a whole book about distributed _Pipelines_\.

_Pipeline_ is a variation of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) with no user sessions \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\], a unidirectional data flow, and often a single message type per communication channel \(which thus becomes a _data stream_\)\. As processed data does not return to the module that requested processing, there is no common concept of request ownership or high\-level \(integration, application\) business logic, which is instead defined by the graph of connections between the components\. On the one hand, as all the services involved are equal and know nothing about each other \(their interfaces are often limited to a single entry point\), it is very easy to reshape the overall algorithm\. On the other hand, the system lacks the abstractness dimension, thus any new use case builds a separate pipeline which may easily turn the architecture into a mess of thousands of intrinsically interrelated pieces when the number of scenarios grows\. Moreover, error handling requires dedicated pipelines that roll back changes to the system’s state which had been committed by earlier steps of a failed use case\.

<details>
<summary>#### Performance</summary>

Because any task for a pipeline is likely to involve all \(or most of, if branched\) its steps, there is no way to optimize away communication\. Therefore, latency tends to be high\. However, as pipeline components are often stateless, multiple instances of individual services or entire pipelines can run in parallel, making _Pipeline_ a highly scalable architecture\.

Another point to observe is that a local pipeline naturally spreads the load among the available CPU cores \(by using one thread per component\) without any explicit locks or thread synchronization\. 

</details>
<details>
<summary>#### Dependencies</summary>

There are three ways to build communication in a pipeline, each with different dependencies:

- _Commands_ make each service depend on the services it sends messages to\. It is easy to add a new input to such a pipeline\.
- With _publish/subscribe_ each service depends on the services it subscribes to\. That case favors downstream branching with multiple consumers\.
- Services may share a _message schema_, in which case all of them depend on it, not on each other\. That allows for reshuffling the services\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Pipeline.png" alt="Pipeline" width=99% align="middle"/>

See the [_Choreography_ chapter](../Part_1_Foundations/Arranging_communication.md#choreography) for more detailed discussion\.

</details>
<details>
<summary>#### Applicability</summary>

_Pipeline_ is <ins>good</ins> for:

- _Experimental algorithms\._ This architecture allows for the data processing steps both to be tested in isolation and connected into complex systems without changing the existing code\.
- _Easy scaling\._ Pipelines tend to evenly saturate all the available CPU cores without any need for custom schedulers\. Stateless services can run distributed, thus the _Pipeline_’s scalability is limited only by its data channels\.
- _Tailoring projects_\. Many pipeline components are abstract enough to be easily reused, greatly reducing the cost of serial development of customized projects once the company builds a collection of common reusable services\.


_Pipeline_ <ins>does not work</ins> for:

- _High number of use cases\._ The number of components and their interactions is going to be roughly proportional to the number of supported use cases and will easily overwhelm any developer or architect if new scenarios are added over time\.
- _Complex use cases_\. Any conditional logic written as two or three lines of code with [_orchestration_](../Part_1_Foundations/Arranging_communication.md#orchestration) is likely to need a separate pipeline and dedicated services with [_choreography_](../Part_1_Foundations/Arranging_communication.md#choreography)\. Errors and corner cases are remarkably difficult to handle \[[FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip)\]\.
- _Low latency_\. Every step of a data packet along its journey between services takes time, not in the least because of data serialization\. Moreover, the next service in the chain may still be busy processing previous data packets or its activation involves the OS scheduler\.


</details>
<details>
<summary>#### Relations</summary>

_Pipeline_:

- Is a kind of [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) with unidirectional communication and often a single input method\.
- Is [involved](../Part_6_Analytics/Comparison_of_architectural_patterns.md#pipelines-in-architectural-patterns) in [_CQRS_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs), [_Polyglot Persistence_ with derived databases](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#variants-with-derived-storage), and [_MVC_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine)\.
- Can be extended with a [_Proxy_](../Part_3_Extension_Metapatterns/Proxy.md#proxy), [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware), or [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository)\.


</details>
### Variants by scheduling

A pipeline may be either always active or just run once in a while:

<details>
<summary>#### Stream processing, Nearline system</summary>

_Stream processing_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] is when the pipeline components \(_jobs, processors, filters, services_ – whatever you prefer to call them\) are actively waiting for input and process each incoming item immediately\. This results in _near\-real\-time_ \(_nearline_\) latency \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] but the pipeline will then always use resources, even when there is nothing for it to process\.

</details>
<details>
<summary>#### Batch processing, Offline system</summary>

_Batch processing_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] happens when a batch of input items is first collected into storage, and then the pipeline is run \(often on a schedule\) to process it\. Such a mode of action is called _offline_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] as the processing results are delayed\. However, the company saves on resources because the pipeline is only active for brief periods of time\.

</details>
### Examples

_Pipelines_ can be local or distributed, linear or branched \(usually trees, but cycles may happen in practice\), they may utilize a feedback engine to keep the throughput of all their components uniform by slowing down faster steps or scaling out slower ones\. In some systems _pipes_ \(channels\) or _filters_ \(services\) persist data\. _Pipes_ may store the processed data in files or databases to enable error recovery and [_event sourcing_](https://microservices.io/patterns/data/event-sourcing.html)\. Filters may need to read or write to a database, which is often [_shared_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository), if the data processing relies on the system’s state\. Moreover, transferring data through a pipe may be implemented as anything ranging from a method call on the next filter to a pub/sub framework\.

Such a variety of options enables the use of pipelines in a wide range of domains\. Notwithstanding, there are a few mainstream types of _Pipeline_ architectures:

<details>
<summary>#### Pipes and Filters, Workflow System</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Pipes and Filters.png" alt="Pipes and Filters" width=95% align="middle"/>

_Pipes and Filters_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3), [EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] usually name a linear local system which obtains data with its _source_, passes the data through a chain of _filters_, connected by _pipes_, and outputs it via a _sink_\. The entire _pipeline_ may run as a single process to avoid the overhead of data serialization\. It may range from a Unix shell script which passes file contents through a series of utilities to a hardware pipeline for image processing in a video [camera](../Part_1_Foundations/Four_kinds_of_software.md#camera)\. The filters tend to be single\-purpose \(handle one type of payload\) and stateless\. In some cases a filter may use dedicated hardware \(for encryption or audio/video processing\)\. The entire pipeline often operates a single data format \([_Stamp Coupling_](../Part_3_Extension_Metapatterns/Shared_Repository.md#inexact-stamp-coupling) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]\)\.

Though most commonly a filter waits for data to appear in its input pipe, processes it, and pushes the result to its output pipe, thus allowing for multiple filters to run in parallel, some implementations may let the source push the data through the entire pipeline all the way to the sink, with each filter directly calling the next filter in the line or, alternatively, the sink can pull the data by making direct upstream calls \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\]\. The last two approaches remove the need for pipes but are then limited to using a single CPU core\.

_Workflow_ \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] is a more modern name for similar stepwise processing which often stores intermediate results in a file or database and may run distributed\. However, the same word generally describes the sequence of high\-level steps in a use case \[[PEAA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#mp)\], and is another name for _application_ or _integration_ logic\.

Examples: Unix shell pipes, processing of video streams, many types of hardware\.

</details>
<details>
<summary>#### Choreographed \(Broker Topology\) Event\-Driven Architecture \(EDA\), Event Collaboration</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Event-Driven Architecture.png" alt="Event-Driven Architecture" width=95% align="middle"/>

_Event\-Driven Architecture_ \(_EDA_\) means that the system is built of services which use events to communicate in a non\-blocking way\. The idea is similar to the [actor model](https://en.wikipedia.org/wiki/Actor_model) of telecom and embedded programming\. Thus, _EDA_ itself does not define anything about the structure of the system \(except that it is not [_monolithic_](../Part_2_Basic_Metapatterns/Monolith.md#monolith)\)\.

In practice, there are [two kinds](https://theburningmonk.com/2020/08/choreography-vs-orchestration-in-the-land-of-serverless/) of _Event\-Driven Architectures_:

- [_Choreographed](../Part_1_Foundations/Arranging_communication.md#choreography) / Broker Topology_ / [_Event Collaboration_](https://martinfowler.com/eaaDev/EventCollaboration.html) \[[DEDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#dds)\] – the events are notifications \(usually via publish/subscribe\) and the services form tree\-like structures, matching our definition of _Pipeline_\.
- [_Orchestrated](../Part_1_Foundations/Arranging_communication.md#orchestration) / Mediator Topology_ / [_Request\-Response Collaboration_](https://martinfowler.com/eaaDev/RequestResponseCollaboration.html) – the events are request/confirmation pairs and usually there is a single entity that drives a use case by sending requests and receiving confirmations\. Such a system corresponds to our [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) metapattern with the supervisor being an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), discussed in a separate chapter\.


An ordinary _Choreographed Event\-Driven Architecture_ \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] is built as a set of subdomain services \(similar to those of the parent [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) metapattern\)\. Each of the services subscribes to notifications from other services which it uses as action/data inputs and produces notifications that other services may rely on\. For example, an email service may subscribe to error notifications from other services in the system to let the users know about troubles that occur while processing their orders\. It will also subscribe to the user data service’s add/edit/delete notifications to keep its user contact database updated\.

This example shows several differences from a typical _Pipes and Filters_ implementation:

- The system supports multiple use cases \(e\.g\. user registration and order processing\)\.
- A service has several entry points \(the email service involves an order error handler and user created handler\)\.
- A notification that a service produces may have many subscribers or no subscribers \(nobody needs to act on our sending an email to a user\)\.


Those points translate to difference in structure: while _Pipes and Filters_ is usually a linear chain of components, _EDA_ entails multiple branched \(and sometimes looped\) event flow graphs over a single set of subdomain services\.

Pipelined _Event\-Driven Architecture_ \(often boosted with [event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)\) works well for highly loaded systems of moderate size, but larger projects are likely to grow prohibitively complex graphs of event flows and service dependencies\. The architecture’s scalability is limited by the services’ databases and the pub/sub framework employed\.

_Event\-Driven Architecture_ may involve a [_Gateway_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) as a user\-facing event source and sink and a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) for an application\-wise pub/sub engine\. [_Front Controller_](../Part_3_Extension_Metapatterns/Combined_Component.md#front-controller) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] or [_Stamp Coupling_](../Part_3_Extension_Metapatterns/Shared_Repository.md#inexact-stamp-coupling) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] are used if it is important to know the state of requests that are being processed by the pipeline\.

Examples: high performance web services\.

</details>
<details>
<summary>#### Data Mesh</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Data Mesh.png" alt="Data Mesh" width=100% align="middle"/>

First and foremost, [_Data Mesh_](https://martinfowler.com/articles/data-mesh-principles.html) \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof), [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] is not a [_Mesh_](../Part_5_Implementation_Metapatterns/Mesh.md#mesh), but rather a _Pipeline_\. This architecture applies [_CQRS_](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) on the system level: it separates the interfaces and channels through which the services change their state \(matching _commands_ or [_OLTP_](https://en.wikipedia.org/wiki/Online_transaction_processing) of _CQRS_\) and the ones used to retrieve their data \(similar to _queries_ or [_OLAP_](https://en.wikipedia.org/wiki/Online_analytical_processing)\)\. That results in two overlapping subsystems, _operational_ and _analytical_, that share most of their nodes\.

The _operational system_ is an ordinary [_Microservices_](../Part_2_Basic_Metapatterns/Services.md#microservices) or [_Event\-Driven Architecture_](#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration)\. 

The _analytical system_ contains _Data Product Quanta_ \(_DPQ_\) – services that provide convenient access \(streaming, replaying, and possibly querying\) to parts of the system’s data\. The _DPQs_ are assembled into a graph akin to _Event\-Driven Architecture_\. There are three kinds of _DPQs_ \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\]:

- A _source\-aligned \(native\) DPQ_ \(_sDPQ_\) is coupled to an operational service and streams \(or provides queries into\) its data\. It is likely to be implemented as a [_Reporting Database_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh)\.
- An _aggregate DPQ_ \(_aDPQ_\) merges and transforms inputs from several sources \(_sDPQs_ or other _aDPQs_\)\. It is similar to a [_Query Service_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh)\.
- A _fit\-for\-purpose \(custom\-made\) DPQ_ \(_fDPQ_\) is an end\-user \(leaf application\) of the _Data Mesh_’s data\. It may collect a dataset for machine learning or let a business analyst do their research\. _fDPQs_ tend to be short\-lived one\-off components\.


There is a pragmatic option to allow an operational service to resort to the analytical system’s _DPQs_ to query other services’ data instead of messaging them directly or implementing a [_CQRS View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) and subscribing it to events that flow in the operational system\.

</details>
<details>
<summary>#### Function as a Service \(FaaS\), Nanoservices \(pipelined\)</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/1/Nanoservices.png" alt="Nanoservices" width=99% align="middle"/>

A [_nanoservice_](../Part_2_Basic_Metapatterns/Services.md#single-function-faas-nanoservices) is, literally, a [function as a service](https://en.wikipedia.org/wiki/Function_as_a_service) \(_FaaS_\) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] – a stateless \(thus perfectly scalable\) component with a single input\. They can run in proprietary cloud [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) over a [_Shared Database_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) and are [chained into pipelines](https://increment.com/software-architecture/the-rise-of-nanoservices/), one per use case\. The code complexity stays low, but as the project grows, the integration will quickly turn into a nightmare of hundreds or thousands of interconnected services\.

_Nanoservices_ are good for rapid development of small elastic \(dynamically scalable\) applications\. The supported load is limited by the _Shared Database_, and the project evolvability is limited by the complexity of scenarios\. As any use case is going to involve many asynchronous steps, latency is not a strong side of _Nanoservices_\.

</details>
### Evolutions

_Pipeline_ [inherits its set of evolutions from _Services_](../Part_2_Basic_Metapatterns/Services.md#evolutions)\. Filters can be added, split in two, merged, or replaced\. Many systems employ a [_Middleware_](../Part_3_Extension_Metapatterns/Middleware.md#middleware) \(a pub/sub or pipeline framework\), a [_Shared Repository_](../Part_3_Extension_Metapatterns/Shared_Repository.md#shared-repository) \(which may be a database or a file system\), or [_Proxies_](../Part_3_Extension_Metapatterns/Proxy.md#proxy)\.

There are a couple of pipeline\-specific evolutions, with more details provided in [Appendix E](../Part_7_Appendices/Appendix_E_Evolutions_.md#appendix-e-evolutions):

- The first service of the _Pipeline_ can be promoted to a [_Front Controller_](../Part_3_Extension_Metapatterns/Combined_Component.md#front-controller) \[[SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] which tracks the status updates for every request it handles\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline promote Front Controller.png" alt="Pipeline promote Front Controller" width=100% align="middle"/>

- Adding an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) turns a _Pipeline_ into normal [_Services_](../Part_2_Basic_Metapatterns/Services.md#services)\. As the high\-level business logic moves into the orchestration layer, the filters don’t need to interact directly, therefore the inter\-filter communication channels disappear and the system becomes identical to _Orchestrated Services_\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline use Orchestrator.png" alt="Pipeline use Orchestrator" width=100% align="middle"/>

### Summary

A _Pipeline_ represents a data processing algorithm as a sequence of steps\. It not only subdivides the system’s code into smaller components but is also very flexible: its parts are easy to add, remove, or replace\. Multiple use cases can be built over the same set of services\. Scalability is good\. Event replay helps with debugging\. However, its operational complexity restricts the architecture to smaller domains with a limited number of scenarios\.

