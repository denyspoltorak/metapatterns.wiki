## Hexagonal Architecture

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Main/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=100% align="middle"/>

_Trust no one\._ Protect your code from external dependencies\.

<ins>Known as:</ins> Hexagonal Architecture, or originally as Ports and Adapters\.

<ins>Variants:</ins> 

By placement of adapters:

- Adapters on the external component’s side\.
- Adapters on the _core_ side\.


Examples – [Hexagonal Architecture](https://herbertograca.com/2017/09/14/ports-adapters-architecture/):

- Hexagonal Architecture / [Ports and Adapters](https://alistair.cockburn.us/hexagonal-architecture/),
- DDD\-Style Hexagonal Architecture \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\] / [Onion Architecture](https://herbertograca.com/2017/09/21/onion-architecture/) / [Clean Architecture](https://herbertograca.com/2017/09/28/clean-architecture-standing-on-the-shoulders-of-giants/)\.


Examples – [Separated Presentation](https://martinfowler.com/eaaDev/SeparatedPresentation.html):

- \(_Layered_\) [Model\-View\-Presenter](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-presenter) \(MVP\), [Model\-View\-Adapter](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html#MVA-Model-View-Adapter) \(MVA\), [Model\-View\-ViewModel](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-view_model) \(MVVM\), [Model 1](https://lostechies.com/derekgreer/2007/08/25/interactive-application-architecture/) \(MVC1\), Document\-View \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\],
- \(_Pipelined_\) Model\-View\-Controller \(MVC\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] / [Action\-Domain\-Responder](https://github.com/pmjones/adr#action-domain-responder) \(ADR\) / [Resource\-Method\-Representation](https://herbertograca.com/2018/08/31/resource-method-representation/) \(RMR\) / [Model 2](https://lostechies.com/derekgreer/2007/08/25/interactive-application-architecture/) \(MVC2\) / [Game Development Engine](https://slideplayer.com/slide/12426213/)\.


<ins>Structure:</ins> A monolithic business logic extended with a set of \(adapter, component\) pairs that encapsulate external dependencies\.

<ins>Type:</ins> Implementation\.

| _Benefits_ | _Drawbacks_ |
| --- | --- |
| Isolates business logic from external dependencies | Suboptimal performance |
| Facilitates the use of stubs/mocks for testing and development | The vendor\-independent interfaces must be designed before the start of development |
| Allows for qualities to vary between the external components and the business logic |  |
| The programmers of business logic don’t need to learn any external technologies |  |


<ins>References:</ins> [Herberto Graça’s chronicles](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/) is the main collection of patterns from this chapter\. _Hexagonal Architecture_ has [the original article](https://alistair.cockburn.us/hexagonal-architecture/) and a brief summary of its layered variant in \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\. Most of the _Separated Presentation_ patterns are featured on Wikipedia and there are collections of them from [Martin Fowler](https://martinfowler.com/eaaDev/uiArchs.html), [Anthony Ferrara](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html) and [Derek Greer](https://lostechies.com/derekgreer/2007/08/25/interactive-application-architecture/)\.

_Hexagonal Architecture_ is a variation of [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins) that aims for total self\-sufficiency of business logic\. Any third\-party tools, whether libraries, services or databases, are hidden behind [_adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] that translate the external module’s interface into a _service provider interface_ \(_SPI_\) defined by the _core_ module and called _port_\. The core’s business logic depends only on the ports that its developers defined – a perfect use of [_dependency inversion_](https://en.wikipedia.org/wiki/Dependency_inversion_principle) – and manipulates interfaces that were designed in the most convenient way\. The benefits of this architecture include the core’s cross\-platform nature, easy development and testing with [stubs or mocks](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub), support for event replay and protection from [vendor lock\-in](https://en.wikipedia.org/wiki/Vendor_lock-in)\. It also allows for replacement of any external library at late stages of the project\. The flexibility is paid for with a somewhat longer system design stage and lost optimization opportunities\. There is also a high risk to design a leaky abstraction – an SPI that looks generic but whose contract matches that of the component it encapsulates, making it much harder than expected to change the component’s vendor\.

> _Stubs_ and _mocks_ are [_test doubles_](https://martinfowler.com/bliki/TestDouble.html) – simplistic replacements for real\-world components\. They are used to run the business logic in isolation – without the need to deploy any heavyweight libraries or services the logic may depend upon\. A _stub_ supports a single usage scenario in a single test case while a _mock_ is more generic – its behavior is programmed on a per test basis\.

<details>
<summary>#### Performance</summary>

_Hexagonal Architecture_ is a strange beast performance\-wise\. The generic interfaces \(ports\) between the core and adapters stand in the way of whole\-system optimization and may add context switching\. Still, at the same time, each adapter concentrates all the vendor\-specific code for its external dependency, which makes the adapter a perfect single place for aggressive optimization by an expert or consultant who is proficient with the adapted third\-party software but does not have time to learn the details of your business logic\. Thus, some opportunities for optimization are lost while others emerge\.

In rare cases the system may benefit from direct communication between the adapters\. However, that requires several of them to be compatible or polymorphic, in which case your _Hexagonal Architecture_ may in fact be a kind of shallow [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\. Examples include a service that uses several databases which are kept in sync through [_Change Data Capture_](https://www.dremio.com/wiki/change-data-capture/) \(_CDC_\) or a telephony gateway that interconnects various kinds of voice devices\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Performance/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=90% align="middle"/>

</details>
<details>
<summary>#### Dependencies</summary>

Each [adapter](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) breaks the dependency between the core that contains business logic and an adapted component\. This makes all the system’s components mutually independent – and easily interchangeable and evolvable – except for the adapters themselves, which are small enough to be rewritten as need arises\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Dependencies/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=84% align="middle"/>

</details>
<details>
<summary>#### Applicability</summary>

_Hexagonal Architecture_ <ins>benefits</ins>:

- _Medium\-sized or larger components\._ The programmers don’t need to learn details of external technologies and may concentrate on the business logic instead\. The code of the _core_ becomes smaller as all the details of managing external components are moved into their _adapters_\.
- _Cross\-platform development\._ The core is naturally cross\-platform as it does not depend on any \(platform\-specific\) libraries\.
- _Long\-lived products_\. Technologies come and go, your product remains\. Always be ready to change the technologies it uses\.
- _Unfamiliar domain\._ You don’t know how much load you’ll need your database to support\. You don’t know if the library you selected is stable enough for your needs\. Be prepared to replace vendors even after the public release of your product\.
- _Automated testing\._ [Stubs and mocks](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) are great for reducing load on test servers\. And stubs for the SPIs which you wrote yourself are easy as a pie\.
- _Zero bug tolerance\._ SPIs allow for event replay\. If your business logic is deterministic, you can [reproduce your user’s bugs in your office](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/)\.


_Hexagonal Architecture_ <ins>is not good</ins> for:

- _Small components\._ If there is little business logic, there is not much to protect, while the overhead of defining SPIs and writing adapters is high compared to the total development time\.
- _Write\-and\-forget projects\._ You don’t want to waste your time on long\-term survivability of your code\.
- _Quick start_\. You need to show the results right now\. No time for good architecture\.
- _Low latency_\. The adapters slow down communication\. This is somewhat alleviated by creating direct communication channels between the adapters to bypass the core\.


</details>
<details>
<summary>#### Relations</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Relations/Hexagonal Architecture.png" alt="Hexagonal Architecture" width=100% align="middle"/>

_Hexagonal Architecture_:

- Is a kind of [_Plugins_](../Part_5_Implementation_Metapatterns/Plugins.md#plugins)\.
- May be a shallow [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy)\.
- Implements [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) or [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Extends [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith), [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers) or, rarely, [_Services_](../Part_2_Basic_Metapatterns/Services.md#services) with one or two layers of _services_\.
- The [_MVC_ family of patterns](#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) is also [derived](../Part_6_Analytics/Comparison_of_architectural_patterns.md#pipelines-in-architectural-patterns) from [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.


</details>
### Variants by placement of adapters

One possible variation in a distributed or asynchronous _Hexagonal Architecture_ is the deployment of [_adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), which may reside adjacent to the core or with the components they adapt:

<details>
<summary>#### Adapters on the external component side</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Hexagonal - Adapters with Components.png" alt="Hexagonal - Adapters with Components" width=93% align="middle"/>

If your team owns the component adapted, the _adapter_ may be placed next to it\. That usually makes sense because a single domain message \(in the terms of your business logic\) tends to unroll into a series of calls to an external component\. The fewer messages you send, the faster your system is\.

This resembles [_Sidecar_](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#heading=h.d9s7thhgp6q9) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] and [_Open Host Service_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.

</details>
<details>
<summary>#### Adapters on the core side</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Hexagonal - Adapters with the Core.png" alt="Hexagonal - Adapters with the Core" width=100% align="middle"/>

Sometimes you need to adapt an external service which you don’t control\. In that case the only real option is to place its _adapter_ together with your _core_ logic\. In theory, the adapter can be deployed as a separate component, maybe in a [_Sidecar_](../Part_3_Extension_Metapatterns/Proxy.md#on-the-system-side-sidecar) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\], but that may slow down communication\.

This approach resembles [_Ambassador_](https://docs.google.com/document/d/1hzBn-RzzNDcArAWcvXaXgw2nl6O_ryDKE51Xve18zOs/edit?pli=1&tab=t.0#heading=h.ko68gfp4bjq0) \[[DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] and [_Anticorruption Layer_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \[[DDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced)\]\.

</details>
### Examples – Hexagonal Architecture

_Hexagonal Architecture_ protects business logic from all its dependencies\. It is simple and unambiguous\. It does not come in many shapes:

<details>
<summary>#### Hexagonal Architecture, Ports and Adapters</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Monolithic Hexagonal.png" alt="Monolithic Hexagonal" width=100% align="middle"/>

Just like [_MVC_](#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) it is based on, the original _Hexagonal Architecture_ \([_Ports and Adapters_](https://alistair.cockburn.us/hexagonal-architecture/)\) does not care about the contents or structure of its _core_ – it is all about isolating the core from the environment\. The core may have layers or modules or even plugins inside, but the pattern has nothing to say about them\.

</details>
<details>
<summary>#### DDD\-Style Hexagonal Architecture, Onion Architecture, Clean Architecture</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/Layered Hexagonal.png" alt="Layered Hexagonal" width=100% align="middle"/>

As _Hexagonal Architecture_ built upon the [DDD](https://en.wikipedia.org/wiki/Domain-driven_design)’s idea of isolating business logic with [_Adapters_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository), it was quickly integrated back into DDD \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof)\]\. However, as _Ports and Adapters_ appeared later than the [original DDD book](../Part_7_Appendices/Appendix_B_Books_referenced_.md#appendix-b-books-referenced), there is no universal agreement on how the thing should work:

- The cleanest way is for the _domain_ layer to have nothing to do with the database – with this approach the _application_ asks the [_repository_](../Part_3_Extension_Metapatterns/Proxy.md#adapter-anticorruption-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-hardware-abstraction-layer-hal-operating-system-abstraction-layer-osal-platform-abstraction-layer-pal-database-abstraction-layer-dbal-or-dal-database-access-layer-data-mapper-repository) \(the database _adapter_\) to create _aggregates_ \(domain objects\), then executes its business actions on the aggregates and tells the repository to save the changed aggregates back to the database\.
- Others say that in practice the logic inside an aggregate may have to read additional information from the database or even depend on the result of persisting parts of the aggregate\. Thus it is the aggregate, not the application, which should save its changes, and the logic of accessing the database leaks into the domain layer\.
- [_Onion Architecture_](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/), one of early developments of _Hexagonal Architecture_ and DDD, always splits the domain layer into a _domain model_ and a _domain services_\. The _domain model_ layer contains classes with business data and business logic, which are loaded and saved by the _domain services_ layer just above it\. And the upper _application services_ layer drives use cases by calling into both domain services and domain model\.
- There is also [_Clean Architecture_](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) which seems to generalize the approaches above without delving into practical details – thus the way it saves its aggregates remains a mystery\.


</details>
### Examples – Separated Presentation

[_Separated Presentation_](https://martinfowler.com/eaaDev/SeparatedPresentation.html) protects business logic from a dependency on _presentation_ \(interactions with the system’s user via a window, command line, or web page\)\. There is a [great variety](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html) of such patterns, commonly known as _Model\-View\-Controller_ \(MVC\) alternatives\. They are derived from _Hexagonal Architecture_ by omitting every component not directly involved in user interactions and make three structurally distinct groups:

- Bidirectional flow – the _view_ \(user\-facing component\) both receives input and produces output and there is often an explicit _adapter_ between it and the main system, resulting in [_Layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\.
- Unidirectional flow – the _controller_ receives input while the _view_ produces output, [forming](../Part_6_Analytics/Comparison_of_architectural_patterns.md#modelviewcontroller-mvc) a kind of [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\.
- Hierarchical with multiple _models_, [discussed](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc) in the [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) chapter\.


All of them aim at making the business logic presentation\-agnostic \(thus cross\-platform and developed by an independent team\), but differ in their complexity, flexibility and best use cases\.

<details>
<summary>#### Model\-View\-Presenter \(MVP\), Model\-View\-Adapter \(MVA\), Model\-View\-ViewModel \(MVVM\), Model 1 \(MVC1\), Document\-View</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/MVP.png" alt="MVP" width=100% align="middle"/>

_MVP_\-style patterns pass user input and output through one or more presentation [_layers_](../Part_2_Basic_Metapatterns/Layers.md#layers)\. Each pattern includes:

- _View_ – the interface exposed to users\.
- An optional intermediate layer that translates between the _view_ and _model_\. It is the component which differentiates the patterns, both in name and function\.
- _Model_ – the whole system’s business logic and infrastructure, now independent from the method of presentation \(CLI, UI or web\)\.


_Document\-View_ \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa)\] and [_Model 1_](https://stackoverflow.com/questions/796508/what-is-the-actual-difference-between-mvc-and-mvc-model2) \(_MVC1_\) skip the intermediate layer and connect the _view_ directly to the _model_ \(_document_\)\. These are the simplest [_Separated Presentation_](https://martinfowler.com/eaaDev/SeparatedPresentation.html) patterns for UI and web applications, correspondingly\.

In a [_Model\-View\-Presenter_](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-presenter) \(_MVP_\), the _presenter_ \([_Supervising Controller_](https://martinfowler.com/eaaDev/SupervisingPresenter.html)\) receives input from the _view_, interprets it as a call to one of the model’s methods, retrieves the call’s results and shows them in the view, which is often completely dumb \([_Passive View_](https://martinfowler.com/eaaDev/PassiveScreen.html)\)\. A complex system may feature multiple view\-presenter pairs, one per UI screen\.

A [_Model\-View\-Adapter_](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html#MVA-Model-View-Adapter) \(_MVA_\) is quite similar to _MVP_, but it chooses the adapter on a per session basis while reusing the view\. For example, an unauthorized user, a normal user, and an admin would access the model through different adapters that would show them only the data and actions available with their permissions\.

A [_Model\-View\-ViewModel_](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-view_model) \(_MVVM_\) uses a stateful intermediary \(_ViewModel_ or [_Presentation Model_](https://martinfowler.com/eaaDev/PresentationModel.html)\) which resembles a [_Response Cache_](../Part_3_Extension_Metapatterns/Proxy.md#response-cache-readthrough-cache-writethrough-cache-writebehind-cache-cache-caching-layer-distributed-cache-replicated-cache), [_Materialized View_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#memory-image-materialized-view), [_Reporting Database_](../Part_4_Fragmented_Metapatterns/Polyglot_Persistence.md#reporting-database-cqrs-view-database-eventsourced-view-sourcealigned-native-data-product-quantum-dpq-of-data-mesh) or _Read Model_ of [_CQRS_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#command-query-responsibility-segregation-cqrs) – it stores all the data shown in the view in a form which is convenient for the view to [bind to](https://en.wikipedia.org/wiki/Data_binding)\. Changes in the view are propagated to the ViewModel which translates them into requests to the underlying application \(the true model\)\. Changes in the model \(independent or resulting from user actions\) are propagated to the ViewModel and, eventually, to the view\.

All those patterns exploit modern OS or GUI frameworks’ widgets which handle and process mouse and keyboard input, thus [removing](https://mvc.givan.se/papers/Twisting_the_Triad.pdf) the need for a separate \(input\) _controller_ \(see below\)\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/MVP - subtypes.png" alt="MVP - subtypes" width=100% align="middle"/>

</details>
<details>
<summary>#### Model\-View\-Controller \(MVC\), Action\-Domain\-Responder \(ADR\), Resource\-Method\-Representation \(RMR\), Model 2 \(MVC2\), Game Development Engine</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/MVC.png" alt="MVC" width=100% align="middle"/>

When your presentation’s input and output diverge \(raw mouse movement vs 3D graphics in UI, HTTP requests vs HTML pages in websites\), it makes sense to separate the presentation layer into dedicated components for input and output\.

_Model\-View\-Controller_ \(_MVC_\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] allows for cross\-platform development of hand\-crafted UI applications \(which was necessary before universal UI frameworks emerged\) by abstracting the system’s _model_ \(its main logic and data, the _core_ of _Hexagonal Architecture_\) from its user interface containing platform\-specific _controller_ \(input\) and _view_ \(output\):

- The _controller_ translates raw input into calls to the business\-centric model’s API\. It may also hide or lock widgets in the view when the model’s state changes\.
- The _model_ is the main UI\-agnostic application which executes controller’s requests and notifies the view and, optionally, controller when its data changes\.
- Upon receiving a notification, the _view_ reads, transforms, and presents to the user the subset of the model’s data which it covers\.


Each widget on the screen [may have](https://martinfowler.com/eaaDev/uiArchs.html#ModelViewController) its own model\-view pair\. The absence of an intermediate layer between the view and model makes the view heavyweight as it has to translate the model's data format into something presentable to users – the flaw addressed by the _MVP_ \(3\-layered\) patterns discussed above\.

Both [_Action\-Domain\-Responder_](https://github.com/pmjones/adr#action-domain-responder) \(_ADR_\) and [_Resource\-Method\-Representation_](https://herbertograca.com/2018/08/31/resource-method-representation/) \(_RMR_\) are web layer patterns\. An _action_ \(_method_\) receives a request, calls into a _domain_ \(_resource_\) to make changes and retrieve data and brings the results to a _responder_ \(_representation_\) which prepares the return message or web page\. _ADR_ is technology\-agnostic while _RMR_ is HTTP\-centric\.

[_Model 2_](https://stackoverflow.com/questions/796508/what-is-the-actual-difference-between-mvc-and-mvc-model2) \(_MVC2_\) is a similar pattern from the Java world with integration logic [implemented](https://github.com/pmjones/adr/blob/master/MVC-MODEL-2.md) in the controller\.

A [_game development engine_](https://slideplayer.com/slide/12426213/) creates a higher\-level abstraction over input from mouse / keyboard / joystick and output to sound card / GPU while more powerful engines may also [model physics](https://discussions.unity.com/t/unity3d-architecture/565787) and character interactions\. The role is quite similar to what the original _MVC_ did, with a couple of differences:

- Games often have to deal with the low\-level and very chatty interfaces of hardware components, thus the input and output are at the bottom side of the system diagram\.
- The framework itself makes a cohesive layer, becoming a kind of [_Microkernel_](../Part_5_Implementation_Metapatterns/Microkernel.md#microkernel)\.


Another difference is that while _MVC_ provides for changing target platforms by rewriting its minor components \(_view_ and _controller_\), you are very unlikely to change your game framework – instead, it is the framework itself that makes all the platforms look identical to your code\.

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/Variants/4/MVC - subtypes.png" alt="MVC - subtypes" width=100% align="middle"/>

</details>
### Summary

_Hexagonal Architecture_ isolates a component’s business logic from its external dependencies by inserting _adapters_ between them\. It protects from _vendor lock\-in_ and allows for late changes of third\-party components but requires all the APIs to be designed before programming can start and often hinders performance optimizations\.

