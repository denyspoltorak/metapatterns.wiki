Several architectural patterns involve a unidirectional data flow – a [*pipeline*](https://en.wikipedia.org/wiki/Pipeline_(software))\. Strictly speaking, every data packet in a pipeline should:

- Move through the system over the same *route* with no loops\.
- Be of the same *type*, as a part of a *data stream*\.
- Retain its *identity* on the way\.
- Retain *temporal order* – the sequence of packets remains the same over the entire pipeline\.


Staying true to all of these points makes *Pipes and Filters* – one of the oldest known architectures\. Yet there are other architectures that discard one or more of those conditions:

## [Pipes and Filters](<Pipeline#pipes-and-filters-workflow-system>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png" alt="Pipes and Filters where a data stream originates with the source, passes several filters, and ends in a sink." loading="lazy" width=100%/>
</a>
</div>

[*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>) is about stepwise [processing of a data stream](<Four kinds of software#streaming-continuous-raw-data-input>)\. Each piece of data \(a video frame, a line of text, or a database record\) passes through the entire system\.

This architecture is easy to build and it has a wide range of applications, from hardware to data analytics\. Though each pipeline specializes in a single use case, it is often possible to build many different pipelines from the same set of generic components, which is actually practiced by Linux admins in their use of shell scripts \[[DDIA](<Books referenced#ddia>)\]\.

## [Choreographed Event\-Driven Architecture](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png" alt="Parcel delivery example with different pipelines for individual parcels and trucks of parcels." loading="lazy" width=100%/>
</a>
</div>

Relaxing the *type* and loosening the *identity* criteria opens the way to [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), in which a service publishes notifications about everything it does which may be of interest to other services\. In such a system:

- There are multiple kinds of events going in different directions, as if several branched pipelines were built over the same set of services\.
- A service may aggregate multiple incoming events to publish a single, seemingly unrelated, event later, when a certain condition is met\. For example, a warehouse delivery collects individual orders till it gets a truckload of them, or until the evening comes and no new orders are accepted\.


This architecture covers way more complex use cases than [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>), because multiple pipelines are present in the system and because processing an event is allowed to have loosely related consequences \(as with the parcel and truck\)\.

## [Command Query Responsibility Segregation](<Layered Services#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png" alt="In CQRS data passes through a pipeline formed of the command backend, OLTP database, OLAP database, and the query backend." loading="lazy" width=100%/>
</a>
</div>

When data from events is stored for a future use \(as with the aggregation above\), both the *type* and the *temporal order* are ignored, but the data *identity* may be retained\. A [*CQRS*\-based system](<Layered Services#command-query-responsibility-segregation-cqrs>) separates the paths for write \(*command*\) and read \(*query*\) requests, making a kind of data processing pipeline with the database, which stores events for an indeterminate amount of time, in the middle\. It is the database that reshuffles the order of events, as a record it stores may be queried at any time, maybe in a year from its addition – or never at all\.

## [Model\-View\-Controller](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) \(MVC\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png" alt="Events from the mouse pass to the controller and the model, and those from the model - to the view and display." loading="lazy" width=100%/>
</a>
</div>

[*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) completely neglects the *type* and *identity* limitations\. It is a coarse\-grained pattern where the input source produces many kinds of events that go to the main module which does something and outputs another stream of events which have no obvious relation to the input\. A mouse click does not necessarily result in a screen redraw, while a redraw may happen on timer without any user actions\. In fact, this pattern conjoins two separate, short pipelines\.

## Summary

There are four architectures with unidirectional data flow, which is characteristic of [*pipelines*](<Pipeline>):

- [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>),
- [*Choreographed Event\-Driven Architecture* \(*EDA*\)](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>),
- [*Command \(and\) Query Responsibility Segregation* \(*CQRS*\)](<Layered Services#command-query-responsibility-segregation-cqrs>),
- [*Model\-View\-Controller* \(*MVC*\)](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>)\.


The first two, being true pipelines, are built around data processing and transformation, while for the others it is just an aspect of implementation – their separation of input and output yields pairs of streams\.

| \<\< [Sharing functionality or data among services](<Sharing functionality or data among services>) | ^ [Comparison of architectural patterns](<Comparison of architectural patterns>) ^ | [Dependency inversion in architectural patterns](<Dependency inversion in architectural patterns>) \>\> |
| --- | --- | --- |