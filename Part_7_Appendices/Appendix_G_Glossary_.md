## Appendix G\. Glossary\.

_Abstractness_ – the scope of information that a _concept_ operates\. Highly abstract _concepts_ describe the _system’s_ behavior in less words\.

_Action_ – an act of a _system_ that changes its environment\.

_API_ \(_application programming interface_\) – a set of _methods_ or _messages_ that a _component_ exposes to its _clients_\.

_Application_ – the most _abstract_ layer that usually _integrates components_ of a less _abstract_ layer\.

_Architectural pattern_ – a way to structure a _system_ or a part of a _system_ to achieve desirable properties \(address a set of _forces_\)\.

_Architectural style_ – see _architecture_\.

_Architecture_ – the structure of a system\. It comprises _components_ and their _interactions_\.

_ASS diagram_ – a _structural diagram_ with _abstraction_, _subdomain_ and _sharding_ for coordinates\.

_Asynchronous communication_ – the mode of _communication_ when the sender of the _request message_ does not stop the execution of its _scenario_ to wait for the confirmation message\.

_Attack surface_ – the amount of _components_ and functionality that faces an external network \(potentially exposed to hackers\)\.

_Availability_ – the percentage of time that the _system_ is operational \(satisfies its _users_\)\.

_Bounded context_ – a subset of _requirements_ and code that shares a set of _concepts_\. Usually consists of internals of a _component_ and _APIs_ of all the _components_ it uses\.

_Business logic_ – the thing that _users_ pay for\. It is the heart of the business and is usually the largest part of the _project_\. You cannot buy _business logic_, only _implement_ it\. _Business logic_ comprises _use cases_ and _business rules_\.

_Business rules_ – _domain concepts_ and their relations\. They make the low\-level half of _business logic_\.

_Choreography_ – a kind of _workflow_ in which _components_ that belong to the same level of _abstractness_ cooperate to implement a _use case_\.

_Client_ – an external _component_ or _system_ that makes use of a _component_ or _system_ in question\.

_Cohesion_ – the density of logical connections between entities inside a _component_\.

_Colocated_ – running in the same address space \(process\) on the same hardware\.

_Communication_ – transfer of data or signals in a _system_\.

_Complexity_ – the cognitive load caused by the quantity of entities \(_concepts_ or _modules_\) and their relations that a programmer needs to operate\.

_Component_ – an encapsulated part of a _system_\. It exposes an _API_ to the system's _clients_ and/or other _components_ of the _system_\.

_Concept_ – a notion of an element of a _system's_ behavior, usually present in _requirements_\.

_Contract_ – the informal rules for the behavior of a _component_ expected by its _clients_\.

_Control_ – a kind of system that supervises physical entities or external programs\.

_Coupling_ – the density of logical connections between _components_\.

_Cross\-cutting concern_ – a functionality that should be present in multiple _components_\.

_Debugging_ – trying to force the _system_ to behave correctly from the user’s point of view\.

_Deployment_ – uploading a _component_ to the hardware that will execute it\.

_Design_ – planning for the best way to write code\.

_Design_ – see _architecture_\.

_Design space_ – the multitude of possible ways to _design_ a given project\.

_Development_ – building a _project_ for its _users_\. Usually involves intermixed _design_, _implementation_, _debugging_ and _testing_ phases\.

_Distributed_ – spread over multiple computers that _communicate_ via a network\.

_Domain_ – the whole of knowledge \(including _requirements_\) that is needed to build a _system_\.

_Domain_ – the middle layer of a _system_ that contains its _business rules_\.

_Event_ – a signal that carries some meaning for a _system_ or _component_\. _Events_ may carry data\.

_Fault tolerance_ – the ability of a _system_ to remain \(at least partially\) operational if one or more of its _components_ fail \(become inaccessible due to a hang, crash or a hardware failure\)\.

_Forces_ – expected properties of a _system_ \(such as its stability or response time\) which are crucial for the _system_ to be built, _deployed_ and used successfully\.

_Functional requirements_ – the _requirements_ that describe _inputs_ and _outputs_ of a _system_, but not its _performance_ or stability\.

_Global use case_ – a _use case_ that involves most of the _components_ of a _system_\. Such _scenarios_ are strongly affected by the _system’s_ structure\.

_Implementation_ – the process of writing code\.

_Implementation_ – internals of a _component_\.

_Infrastructure_ – the lowest layer of a _system_ that provides general\-purpose functionality \(tools\) to its upper layers\.

_Input_ – _events_ or data that a _system_ reacts to\.

_Integration_ – see _orchestration_\.

_Integration complexity_ – the _complexity_ of understanding how individual _components interact_ to make a _system_\.

_Interactions_ – the kinds and routes of _communication_ between _components_ of a _system_\.

_Interface_ – see _API_\.

_Latency_ – the delay between a _system’s_ receiving _input_ and producing a corresponding _output_\.

_Layers_ – _components_ of a _system_ partitioned by the level of _abstraction_\.

_Messaging_ – communication by sending short pieces of data\.

_Method call_ – invocation of an _interface_ method \(or procedure\) of a _component_ by another _component_\.

_Metapattern_ – a cluster of _patterns_ that have similar _structural diagrams_ and address related issues\.

_Module_ – a _colocated_ \(in\-process\) _component_\.

_Non\-functional requirements_ \(_NFR_s\) – see _forces_\.

_Notification_ – an _event_ that one _component_ sends to another _component_\(s\) to inform them of some change\.

_Operational complexity_ – see _integration complexity_\.

_Orchestration_ – a kind of _workflow_ where a single dedicated _component_ \(_Orchestrator_\) makes use of \(usually multiple\) less _abstract components_\. _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] is a good example\.

_Output_ – _actions_ or data that a _system_ produces\.

_Pattern_ – a documented approach \(blueprint\) for solving a recurrent programming issue\.

_Pattern Language_ – a set of interrelated _patterns_ intended to cover most aspects of _designing systems_ in a target _domain_\.

_Performance_ – a measure of a _system_’s _throughput_, _latency_ and _resource_ consumption\.

_Persistent data_ – data which survives rebooting the software\.

_Pipeline_ – a set of _components_ for stepwise _processing_ of data\.

_Processing_ – transformation of _input_ data into _output_ data\.

_Project_ – the process of making a _system_\.

_Pub/sub \(publish/subscribe\)_ – a mode of _communication_ when one _component_ \(_subscriber_\) receives a subset of _notifications_ from another _component_ \(_publisher_\)\. It is the _subscriber_ that chooses which _notifications_ it is interested in\.

_Qualities_ – the properties which a _component_ or \(sub\)_system_ manifests to satisfy _forces_\.

_Real\-time_ – a _force_ that requires the _system_ to respond to incoming _events_ immediately\.

_Request/confirmation_ – a pair of _messages_ between two _components_ \(Requestor and Executor\)\. The _request_ describes an _action_ that the requestor wants the executor to run \(R =\> E\)\. The _confirmation_ describes the results of the execution \(R \<= E\)\.

_Requirements_ – a set of rules that describe the correct \(expected\) behavior of the _system_\.

_Resources_ – CPU, memory, network bandwidth and other stuff that costs money\.

_Scaling_ – ability to increase _throughput_ of a system by providing it with more _resources_\.

_Scenario_ – see _use case_\.

_Service_ – a _distributed component_\.

_Services_ – _components_ of a _system_ partitioned by _subdomain_\.

_Sharding_ – deploying multiple instances of a _component_\.

_Single point of failure_ – a software or hardware _component_ which if fails makes the entire _system_ non\-operational\. High\-_availability systems_ should avoid _single points of failure_\.

_SPI_ \(_service provider interface_\) – a set of _methods_ or _messages_ that a _component_ expects to be supported by the _components_ it uses\.

_State_ – data that a _component_ keeps between processing its _inputs_\.

_Structural diagram_ – a graphical representation of the structure of a \(sub\-\)_system_ that shows _components_ and their _interactions_\.

_Stub_ – a very simple _implementation_ of a _module_ that allows other _components_ that use it to run without starting the original _module_\. _Stubs_ are used to _implement modules_ concurrently or _test_ them in isolation\.

_Subdomain_ – a distinct _cohesive_ part of _domain_ knowledge\.

_Synchronous communication_ – the mode of communication when the _requesting component_ waits for results of its _request_ to another _component_ before continuing to run its _task_\.

_System_ – a self\-sufficient set of _communicating components_ that were brought together or _implemented_ to satisfy its _users_ \(by running _use cases_\)\.

_Task_ – a high\-level sequence of execution steps\. Similar to _use case_ or _scenario_\.

_Team_ – a few programmers and testers that work on a _component_\. Teams of more than 5 members lose productivity to communication overhead\.

_Testing_ – checking how satisfactorily the _system_ behaves\.

_Throughput_ – the amount of data a _system_ can _process_ per unit of time\.

_Use case_ – a behavior expected by _system_’s users\. A _system_ is _implemented_ to run _use cases_\. _Use cases_ are the high\-level half of _business logic_\.

_User_ – a human that uses a _system_ and usually pays well if satisfied with its behavior\.

_Vendor lock\-in_ – a pitfall when a _system_ relies on an external provider so much that it is impossible to change the provider\. It is similar to falling prey to a monopoly\.

_Workflow_ – a sequence of actions \(_messages_ or _method calls_\) required to _implement_ a _use case_\.

