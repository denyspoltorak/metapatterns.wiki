## Four kinds of software

Software products vary in their goals which, surprisingly, determine their structure and operation\. The main features of software make a fuzzy continuous space rather than a strict set of well\-defined classification options\. Let’s examine two of its dimensions:

<details>
<summary>#### Source of inputs</summary>

Some systems receive their inputs from users via text commands or UI controls, often mediated by a network protocol\. Such inputs are highly meaningful, structured and compact – processing a single user command often invokes a larger part of the program’s functionality\.

Another kind of system deals with binary data or signals that come from hardware\. Those input sources have low informational payload – a digitized movie is orders of magnitude larger than a book written in a human language and still omits many details of the original text\. Raw inputs often require context \(the program’s state\) to understand their meaning: the same sequence of bits may be treated as a part of a video, audio, executable file or archive – and the correct interpretation is known only from the command your program is running and the name and header of the file it is processing\.

</details>
<details>
<summary>#### Latency constraints</summary>

Programs that control hardware or interface with users need to respond to their inputs in real time\. Milliseconds of delay result in any kind of bad stuff that ranges from negative reviews and lost business opportunities to lost human lives \(which are the same from the business PoV\)\. That kind of software can never block its execution or run long calculations and has to keep all the data involved in memory\.

Other programs are not that time\-constrained – they run a single task for a long time, accessing many files or consulting remote services in the process\. They may use more powerful decision\-making algorithms and all the data in the world – but they are slower to respond\.

Those dimensions make four corner cases that vary in architectural styles:

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/4 Kinds.png" alt="4 Kinds" width=100% align="middle"/>

</details>
### Control \(real\-time, hardware input\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Control - main.png" alt="Control - main" width=100% align="middle"/>

A _control_ application supervises several hardware or software interfaces with the goal of keeping a certain system\-wide _invariant_:

- A fly\-by\-wire program receives readings from the airplane’s sensors and adjusts its [actuators](https://en.wikipedia.org/wiki/Actuator) to keep the vehicle on its course, which is the invariant\.
- When a telephony gateway receives an outgoing call request from one of the devices that it manages, it checks the dialed number, initiates an incoming call to a matching interface, and connects a voice channel between the devices as soon as the destination accepts the call\. The invariant is that calls live in pairs: if a call comes in, it is to be rejected or a derived call should go out of the device\.
- A [_Container Orchestrator_](../Part_5_Implementation_Metapatterns/Microkernel.md#virtualizer-hypervisor-container-orchestrator-distributed-runtime) checks the health of the services it manages and restarts any one which is slow to respond to its keep\-alive request, making sure that all the services are online\.


As a control software must react quickly, it has no time to read from storage or obtain from other components the data it needs to make decisions\. Thus it has to build and maintain in its memory a _model_ of the system it controls:

- An autopilot knows the last measured plane's coordinates, speed, angles and states of all its actuators\.
- A telephony application models both the phones and accounts it supervises and the calls present in the system\.
- A container manager remembers the state of every service it oversees, the time of the last health check and user request statistics \(number of requests and processing time\)\.


When a program receives information from a component it controls, it updates its in\-memory model with the new data and checks if the target invariant still holds:

- A plane should remain on its course, otherwise its [angles](https://en.wikipedia.org/wiki/Aircraft_principal_axes) or thrust must be adjusted\.
- If there is a new incoming call, a VoIP gateway must create a corresponding outgoing call\.
- If a service is known to have not responded for a while, it must be killed and restarted\.


After the compensating action is initiated, the model is updated accordingly, and the software resumes processing events\. After a while it should receive events that confirm that the invariant was restored:

- The new sensor readings will show that the plane is back on its course\.
- The outgoing call will have been accepted and the gateway will connect the voice path between the call parties\.
- The container will have been restarted successfully and will be serving user requests\.


The flow of changes through the system is **M**\-shaped: it starts as a low\-level event, gets interpreted by a hardware driver or protocol stack, and goes up to an [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator), which updates its model and decides if there should be any reaction, which would then go all the way down to the same or another low\-level interface\.

<details>
<summary>#### Variants</summary>

At the architectural level, control systems are [event\-driven](https://en.wikipedia.org/wiki/Event-driven_programming) – their components communicate by messages\. There are several architectures I am aware of:

- [_Monolith_](../Part_2_Basic_Metapatterns/Monolith.md#monolith) is the simplest and fastest implementation, usually tiny enough to run everything in a single [super loop](https://blog.mbedded.ninja/programming/design-patterns/how-to-write-super-loops-in-firmware/)\.
- Plain \([_choreographed_](../Part_1_Foundations/Arranging_communication.md#choreography)\) [_Actors_](../Part_2_Basic_Metapatterns/Services.md#actors) fit systems of trivial logic but massive scale, like messenger backends\. Each actor models the component \(remote device or user\) it interacts with, and there is no global model except for a registry of actors\.
- [_Orchestrated](../Part_1_Foundations/Arranging_communication.md#orchestration) [modules_](../Part_2_Basic_Metapatterns/Services.md#asynchronous-modules-modular-monolith-modulith-embedded-actors) are a better solution for complicated \([_cohesive_](../Part_1_Foundations/Modules_and_complexity.md#coupling-and-cohesion)\) systems that need centralized management\. The [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator) contains the whole system’s model and integration logic\.
- A [_Hierarchical Orchestrator_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#topdown-hierarchy-orchestrator-of-orchestrators-presentationabstractioncontrol-pac-hierarchical-modelviewcontroller-hmvc) can manage even more complex systems\. The _Orchestrator_ may run synchronously with polymorphic specialized components or asynchronously\. In the last case each sub\-orchestrator reacts independently based on its own model but also sends a notification to the high\-level component which builds a global strategy and programs the smaller models of sub\-orchestrators\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Control - variants.png" alt="Control - variants" width=100% align="middle"/>

</details>
<details>
<summary>#### Patterns</summary>

The following patterns are prominent in control software:

- [_Actors_](../Part_2_Basic_Metapatterns/Services.md#actors) – partitioning the domain into self\-consistent asynchronous entities allows fine control over the order of execution of system activities, provided that we run a [preemptive scheduler](https://micrium.atlassian.net/wiki/spaces/osiiidoc/pages/131347/Preemptive+Scheduling) \(from [POSIX real\-time threads](https://man7.org/linux/man-pages/man7/sched.7.html) or [RTOS](https://en.wikipedia.org/wiki/Real-time_operating_system)\) – we can assign top priority to reading data from communication interfaces \(which would quickly overflow if the data is not retrieved\), make reacting to events a bit less urgent, and still have leftovers of our CPU time for such long\-running tasks as file access or strategic planning\.
- [_Proactor_](../Part_2_Basic_Metapatterns/Monolith.md#proactor-one-thread-many-tasks) \[[POSA2](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa1), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] – almost every component is single\-threaded, reactive, and non\-blocking, which makes the system very responsive\. The downside is being unable to represent a multi\-step scenario as a single function, which is usually unimportant as no predefined scenario ever survives event\-driven reality unshattered\. Following a planned path leads directly to your grave\. Proceed stepwise, checking for dangers every millisecond, being ready to jump away from any approaching trouble\.
- _Mediator_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] \(a kind of [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) – when you rely on information from and manage several devices or interfaces, you need a single entity that knows what is going on, makes informed decisions and dispatches commands to be executed\. It integrates all the lower\-level components into a coherent system\. It is a _Mediator_\.
- [_Hexagonal Architecture_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#hexagonal-architecture) – hardware components quickly become obsolete, and if you want your software to survive for a decade, you must be able to change them at will\. And if you want to run, test, and debug your code on your desktop, you often need to [stub](https://martinfowler.com/articles/mocksArentStubs.html) or [mock the hardware](https://stackoverflow.com/questions/38745542/unit-testing-application-interface-to-hardware-to-mock-or-not)\.
- [_Hierarchy_](../Part_4_Fragmented_Metapatterns/Hierarchy.md#hierarchy) – if you manage a variety of interfaces that have the same role \(telephony protocols, account providers, or payment systems\) you want to make them polymorphic towards your main application logic\. In other cases, like [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things), you may need to start reacting immediately with little precision and correct your actions after you have spent more time on better planning, which is achieved through a hierarchy of feedback loops\.


</details>
<details>
<summary>#### Implementation</summary>

In the code we may \(or may not\) see _State_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] \(aka _Objects for States_ \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\]\) close to hardware or protocol interfaces, but the higher\-level logic is likely to depend on multiple parameters which would make too many combinations to write down as state classes, thus it tends to be coded as a decision tree instead\.

System components \(_Actors_\) have private in\-memory data and communicate only by messages\. They are usually single\-threaded and non\-blocking \(_Proactor_\) – this way, the only locks in the system are those protecting the _actors_’ message queues and the global memory manager, which don’t contain anything complicated to block on for a noticeable time\. And as nothing ever blocks, the whole system is extremely responsive\.

Messages may be dispatched through multilevel index arrays or _Visitors_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\]\. Message queues may be shared \(a queue per thread priority\) or private \(a queue per component\)\. With shared queues the destination of a message must either be resolvable from its type \(when there is a single instance of every kind of system component\) or stored in the message’s header\.

</details>
### Interactive \(soft real\-time, user input\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Interactive - main.png" alt="Interactive - main" width=100% align="middle"/>

An _interactive_ software deals with users who expect it to provide immediate feedback to their actions\. Examples include:

- Desktop and mobile applications, from text editors to browsers\.
- Simple games, like chess or tetris\.
- UI of embedded devices, such as clocks or air conditioning systems\.


The user interface layer \([_Separated Presentation_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#examples--separated-presentation)\) receives input \(mouse, keyboard, or touchscreen events\), interprets it as a user action based on the current application’s _state_ \(pressing enter in a text editor may break a line of text in two, begin a new line or even activate a menu item\), forwards the action to the lower levels of the software and displays any feedback received, producing a **U**\-shaped flow\.

<details>
<summary>#### Variants</summary>

Interactive systems vary in a couple of ways:

- The presentation layer may wait for the business logic to execute the user’s action, blocking further user input and screen updates \(air conditioner controller\), or it may asynchronously pass the command to the lower layer and continue processing new user input and showing progress of the already running tasks \(many games\) while the main program is busy with the command\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Interactive - variants 1.png" alt="Interactive - variants 1" width=100% align="middle"/>

- There may be dedicated modules for processing user input and output \([_MVC_ family](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) of patterns\) or both may pass through the same stack of components \([_MVP_ family](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewpresenter-mvp-modelviewadapter-mva-modelviewviewmodel-mvvm-model-1-mvc1-documentview)\)\. The asymmetric approach deals with raw controller input, which is what most games need, while the bidirectional flow operates UI widgets provided by the host OS or GUI framework\.


<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Interactive - variants 2.png" alt="Interactive - variants 2" width=100% align="middle"/>

</details>
<details>
<summary>#### Patterns</summary>

You will likely encounter:

- [_Separated Presentation_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#examples--separated-presentation) – the business logic is unaware of the implementation of the UI layer, though this may not be the case with some games that rely on _game development frameworks_\. This pattern is usually implemented by:
  - [_Model\-View\-Presenter_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewpresenter-mvp-modelviewadapter-mva-modelviewviewmodel-mvvm-model-1-mvc1-documentview) \(MVP\) – two input layers, namely: _view_ which receives input and shows output and _presenter_ which translates between the business logic, called _model_, and the view\.
  - [_Model\-View\-ViewModel_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewpresenter-mvp-modelviewadapter-mva-modelviewviewmodel-mvvm-model-1-mvc1-documentview) \(MVVM\) also has two layers, but the intermediate _ViewModel_ [binds](https://en.wikipedia.org/wiki/Data_binding) to the view and bears its state\.
  - [_Model\-View\-Controller_](../Part_5_Implementation_Metapatterns/Hexagonal_Architecture.md#modelviewcontroller-mvc-actiondomainresponder-adr-resourcemethodrepresentation-rmr-model-2-mvc2-game-development-engine) \(MVC\) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] separates the input \(_controller_\) from the output \(_view_\)\.
- _State_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\], subclassed by \[[POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] into _Objects for States_, _Methods for States_, and _Collections for States_, is prominent in games, though it may not always be implemented explicitly\.
- _Flyweight_, _Command_, _Observer_ and many other \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] patterns originated with desktop software and [may often appear](https://gameprogrammingpatterns.com/contents.html) in games\.


</details>
<details>
<summary>#### Implementation</summary>

The presentation layer may be called into by the desktop environment or it may run in a dedicated thread, for example, to play animations\.

The business logic is likely to rely on its own threads, at least for long\-running actions\.

The presentation would usually subscribe to updates from the business logic\.

</details>
### Streaming \(continuous, raw data input\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Streaming - main.png" alt="Streaming - main" width=100% align="middle"/>

A _streaming_ system processes a long sequence of similar events or data packets, usually by transforming individual items in a predetermined way:

- Each party in an audio call or video conference deals with incoming and outgoing media streams\. For example, incoming audio stream processing involves: saving audio packets to a [jitter buffer](https://bloggeek.me/webrtcglossary/jitter-buffer/) to restore their order, [compensation for lost packets](https://en.wikipedia.org/wiki/Packet_loss_concealment), decoding, equalization, and playback\. Outgoing audio passes through the following steps: [echo suppression or cancelation](https://en.wikipedia.org/wiki/Echo_suppression_and_cancellation), noise reduction, equalization, encoding, adding network headers, and sending packets to the network\.
- An image recognition system applies a [long sequence of transformations](https://keras.io/examples/vision/image_classification_from_scratch/#build-a-model) to every input image\.
- Hardware often works with streams\. For example, a [CPU instruction pipeline](https://en.wikipedia.org/wiki/Instruction_pipelining) comprises at least: instruction fetching, instruction decoding and register fetching, execution, memory access, and register writeback\. High\-end processors may have up to 20 stages\.
- Many UNIX command\-line tools process streams of lines of text, allowing for complex text processing by chaining pre\-existing utilities \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\]\.


Streaming usually passes data through a chain of transformations \([_pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline)\) which differ in functionality but stay at about the same level of abstractness – there are no managers or hierarchy\. Such a **–**\-shaped structure allows for all the specialized components to deal with their chunks of the stream in parallel, which increases the system’s throughput but suffers from moderate to high latency\.

<details>
<summary>#### Variants</summary>

As stream\-processing [_Pipelines_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline) can exploit multiple CPU cores and specialized hardware, they are found everywhere from lowest\-level firmware to large\-scale distributed systems\. \[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] classifies them into:

- [_Stream processing_](../Part_2_Basic_Metapatterns/Pipeline.md#stream-processing-nearline-system), where the pipeline is always alive waiting for more input to come\.
- [_Batch processing_](../Part_2_Basic_Metapatterns/Pipeline.md#batch-processing-offline-system), where the pipeline runs till it finishes processing an input file\.


</details>
<details>
<summary>#### Patterns</summary>

- [_Pipes and Filters_](../Part_2_Basic_Metapatterns/Pipeline.md#pipes-and-filters-workflow-system) \[[POSA1](../Part_7_Appendices/Appendix_B_Books_referenced_.md#peaa), [POSA4](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa3)\] is _the_ stream processing pattern that describes pipelines: the system is built of _filters_ \(individual data processing steps\) connected through _pipes_ \(data channels\)\.


- [_Choreographed Event\-Driven Architecture_](../Part_2_Basic_Metapatterns/Pipeline.md#choreographed-broker-topology-eventdriven-architecture-eda-event-collaboration) \(EDA\) \[[SAP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#sahp), [FSA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#eip), [DDS](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddia)\] and [_Data Mesh_](../Part_2_Basic_Metapatterns/Pipeline.md#data-mesh) \[[LDDD](../Part_7_Appendices/Appendix_B_Books_referenced_.md#gof), [SAHP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#posa5)\] are tree\-like pipelines that process streams of domain events or data, correspondingly\.


\[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] is full of patterns for the distributed processing of event streams\.

</details>
<details>
<summary>#### Implementation</summary>

Every filter is likely to run in its own thread and be unaware of other filters – it only knows where to pull its input from and push its output into\. One common challenge is to [slow down](https://medium.com/@beeindian04/back-pressure-in-data-pipeline-bdc25c6c1d79) a too fast data producer or scale data consumers when too much intermediate data accumulates in the pipe between them\.

</details>
### Computational \(single run, user input\)

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Computational - main.png" alt="Computational - main" width=100% align="middle"/>

Finally, there is a large group of applications created to process long\-running commands:

- A scientific calculation runs for days or weeks to provide insight into the physical reality or validate a new theory\.
- A compiler creates a platform\-specific binary by processing text files with the program’s code\.
- An interpreter runs scripted actions on its user’s behalf\.


In each case the application starts with parsing \(interpreting\) its input, proceeds to execute it in a stepwise \(and likely looped\) manner and finishes by outputting results of the run, making a **W**\-shaped flow\.

<details>
<summary>#### Variants</summary>

Some computational systems are single\-use with a hard\-coded task \(calculation of Pi\) while others can execute a variety of user scenarios \(script interpreters\)\.

</details>
<details>
<summary>#### Patterns</summary>

Long\-running programs with user input are probably the most common, ancient, and well\-studied kind of software, which also inspired many design patterns\. Those of special significance are:

- [_Interpreter_](../Part_5_Implementation_Metapatterns/Microkernel.md#interpreter-script-domainspecific-language-dsl) \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] that supports very complex user commands\.
- _Facade_ \[[GoF](../Part_7_Appendices/Appendix_B_Books_referenced_.md#fsa)\] or [_Process Manager_](../Part_3_Extension_Metapatterns/Orchestrator.md#process-manager-orchestrator) \[[EIP](../Part_7_Appendices/Appendix_B_Books_referenced_.md#deds)\] \(kinds of [_Orchestrator_](../Part_3_Extension_Metapatterns/Orchestrator.md#orchestrator)\) that executes a user command as a sequence of calls to lower\-level components\.


</details>
<details>
<summary>#### Implementation</summary>

You likely have some kind of _parser_ \(complex for SQL or very simple for command\-line parameters\) that transforms user input into a [syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) or a set of flags, correspondingly\. Then there is a kind of _main loop_ which iteratively executes actions, pre\-defined or encoded in the parsed tree, until an _exit condition_ is met or the entire input has been processed\.

Any calls to external components \(OS or libraries\) are likely to be blocking as the computation does not need to react quickly to any additional input – actually, it does not read any input or change its behavior for the entire duration of its run\.

Parts of computations may be offloaded to [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) or [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit)/[TPU](https://en.wikipedia.org/wiki/Tensor_Processing_Unit) because that greatly speeds up number crunching which is often characteristic of long\-running calculations\.

</details>
### Mixed cases

Most real\-life software is too complex to fit the classification outlined above\. It tends to merge the paradigms either by mixing them to find a middle ground or by implementing two or three of them at once\. Let’s inspect a few random examples to see how that happens:

<details>
<summary>#### Camera</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Camera.png" alt="Camera" width=100% align="middle"/>

A digital camera incorporates subsystems of different kinds:

- There is an interactive user interface that receives commands for other components and displays either the video stream from the matrix or the camera’s settings menu\.
- A control layer provides feedback loops to keep the camera focused on a selected object and preserve the overall brightness level and color balance when shooting in automatic mode\.
- An image processing pipeline applies noise reduction, rescaling, and color correction, then either passes the resulting frames to the UI to show them on the screen or proceeds with compressing the frame and storing it as a file\.


</details>
<details>
<summary>#### 3D action game</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/3D action.png" alt="3D action" width=100% align="middle"/>

Games with 3D graphics often bypass the host OS’ [desktop environment](https://en.wikipedia.org/wiki/Desktop_environment) and access the underlying hardware drivers to achieve fine control and improved performance\. Such applications, though pretending to be interactive software driven by user input, strongly resemble control systems by polling hardware with fixed frequency \(the game’s frame rate\)\.

</details>
<details>
<summary>#### SQL database</summary>

<img src="https://raw.githubusercontent.com/denyspoltorak/publications/main/ArchitecturalMetapatterns/4Kinds/Database.png" alt="Database" width=100% align="middle"/>

SQL databases support several kinds of user commands:

- [_Data definition_](https://en.wikipedia.org/wiki/Data_definition_language) and [_data control](https://en.wikipedia.org/wiki/Data_control_language) languages_ \(_DDL_ / _DCL_\) manage the database’s metadata: table definitions and user permissions, correspondingly\.
- [_Data manipulation_](https://en.wikipedia.org/wiki/Data_manipulation_language) and [_data query](https://en.wikipedia.org/wiki/Data_query_language) languages_ \(_DML_ / _DQL_\) write to and read from the tables\.
- [_Procedural language_](https://neon.tech/postgresql/postgresql-plpgsql/introduction-to-postgresql-stored-procedures) \(_PL_\) programs user\-defined functions \(_stored procedures_\)\.


Each kind of command is processed in a unique way:

- When the parser recognizes a DDL or DCL request, it calls a corresponding method that reads or modifies the metadata\. If a table is to be altered, the action will either lock the table for the duration of operation or require a complicated workaround to allow other sessions to access the table while it is being restructured\.
- DML or DQL input is compiled into a tree of elementary operations \(reads, conditions, joins, etc\.\) which is then passed to the _query optimizer_ to be rearranged into a linear sequence of operations that accounts for table sizes and index types\. The execution of the resulting _pipeline_ depends on its type:
  - As a _query_ \(DQL\) does not change anything, it merely [reserves a virtual _snapshot_](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) of the current state of the tables, runs the compiled pipeline on the _snapshot_ \(probably taking quite a while\), streams the output to the client and, finally, releases the snapshot\.
  - _Commands_ \(_DML_\) modify data, thus they involve a few extra steps\. A snapshot is allocated as well, however, now it is writable, storing all the changes to the database the command’s pipeline makes\. Every change is also written to a [_Write\-Ahead Log_](https://en.wikipedia.org/wiki/Write-ahead_logging) \(_WAL_\) [_buffer_](https://stackoverflow.com/questions/39879754/wal-buffers-fills-before-the-transaction-commits)\. When the pipeline or a wrapping transaction completes, the database engine ensures that the data changed in the snapshot is still unchanged in the main database\. In case of a conflict the snapshot and WAL buffer are dropped, a new snapshot is allocated on top of the conflicting changes in the main storage, and the command is re\-applied\. As soon as there are no conflicts, the WAL buffer is flushed to the _WAL file_, which is the single source of truth for the database’s crash recovery\. After that the changes from the snapshot are integrated into the main data storage, marking any updated data structures as _dirty_\. The snapshot and WAL buffer are released, the command returns the number of rows it changed to the user, and another background thread lazily flushes the dirty data to the file system or network storage\.


_Snapshotting_ \([MVCC](https://en.wikipedia.org/wiki/Multiversion_concurrency_control)\) allows long\-running queries \([OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing)\) to return consistent data \(without reporting any concurrent changes from commands\) and commands \([OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing)\) to commit with [no need to lock](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) database records\.

- PL requests are identified by keywords and forwarded to a PL\-dedicated parser which checks their syntax, compiles the user\-defined functions into some kind of pseudocode and stores them for further use by queries or commands\.


Here we have:

- Dynamically created _streaming pipelines_ that represent DQL and DML requests\.
- Heavy reliance on parsers and compilers, like in _computational_ software\.
- A long\-running main application that deals with multiple user requests that often need to be executed quickly, like in _interactive_ applications\.


\[[DDIA](../Part_7_Appendices/Appendix_B_Books_referenced_.md#ddd)\] is dedicated to the implementation of databases, which are indeed way more complex and varied than what I outlined above\.

</details>
### Summary

We can discern four kinds of systems that differ in their goals, architecture, and code:

- _Control_ – supervises hardware and must react with extremely low latency\. It never blocks and relies on an in\-memory model of the system it manages\.
- _Interactive_ – deals with users, should handle their actions and provide feedback in near real time\. Its user\-facing layer tends to be separated from the main logic\.
- _Streaming_ – processes boring sequences of data items\. Such systems are usually assembled from single\-purpose components\.
- _Computational_ – performs a long\-running calculation\. It parses user input to understand its task, then goes deep into its engine to execute it and, finally, pops up the result\.


Complex real\-world software usually involves two or three of these approaches\.

