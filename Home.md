# Architectural Patterns Wiki

This site has multiple goals:

1. #### Become a wiki of architectural patterns

   There are many patterns here. I invested over a year in collecting architectural patterns and styles that relate to the structure of a system. 

   You will find here [*Microservices*](<Services#Microservices>) and [*Microkernel*](<Microkernel>) but not [*Test-Driven Development*](https://herbertograca.com/2018/08/27/distillation-of-tdd-where-did-it-all-go-wrong/) (which is a methodology pattern) or [*Dead Letter Channel*](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html) (a communication pattern).

2. #### Show that patterns make a hierarchy

   There are way too many patterns. Thus some of them are similar, as there are only so many different things a human mind can invent. This wiki groups patterns according to their structure and function, and describes specific features, use cases, benefits and drawbacks for each group of patterns as a whole to outline the big picture and avoid repetition. 

   For example, [*Scatter-Gather* and *MapReduce*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) are almost identical (*Scatter-Gather* lacks the Reduce step) while their relation to [*Saga*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) is more remote but still traceable (each of the three patterns coordinates components of a system).

3. #### Provide an intuitive way to study patterns

   Having patterns arranged into a hierarchy greatly reduces the amount of information one must remember to learn a new pattern as it differs from others in its group in minor details.

   Also, if we can enumerate patterns and see how they relate to each other, then we can [compare them](<Comparison of architectural patterns>) and even spot empty spaces in our knowledge - which is how I discovered [*Polyglot Persistence*](<Polyglot Persistence>).

Places to start:

* [Index of patterns](<Appendix I. Index of patterns>)
* [Diagrams and notation](<About this book#diagrams>)
* [The underlying theory](<Metapatterns>)

You can download this as a book from [GitHub](https://github.com/denyspoltorak/metapatterns) or [Leanpub](https://leanpub.com/metapatterns) (which also features a few testimonials and a detailed table of contents). The work is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

Any help with the content, including adding new patterns or correcting the ones already described, is appreciated.

## Table of Contents:

### [Introduction](<Introduction>)

- [About this book](<About this book>)
- [Metapatterns](<Metapatterns>)
- [System topologies](<System topologies>)

### [Foundations of software architecture](<Foundations of software architecture>)

- [Modules and complexity](<Modules and complexity>)
- [Forces, asynchronicity, and distribution](<Forces, asynchronicity, and distribution>)
- [Four kinds of software](<Four kinds of software>)
- [Arranging communication](<Arranging communication>)
  - [Programming and architectural paradigms](<Programming and architectural paradigms>)
  - [Orchestration](<Orchestration>)
  - [Choreography](<Choreography>)
  - [Shared data](<Shared data>)
  - [Comparison of communication styles](<Comparison of communication styles>)

### [Basic metapatterns](<Basic metapatterns>)

- [Monolith](<Monolith>)
- [Shards](<Shards>)
- [Layers](<Layers>)
- [Services](<Services>)
- [Pipeline](<Pipeline>)

### [Extension metapatterns](<Extension metapatterns>)

- [Middleware](<Middleware>)
- [Shared Repository](<Shared Repository>)
- [Proxy](<Proxy>)
- [Orchestrator](<Orchestrator>)
- [Sandwich](<Sandwich>)

### [Fragmented metapatterns](<Fragmented metapatterns>)

- [Layered Services](<Layered Services>)
- [Polyglot Persistence](<Polyglot Persistence>)
- [Backends for Frontends (BFF)](<Backends for Frontends (BFF)>)
- [Service-Oriented Architecture (SOA)](<Service-Oriented Architecture (SOA)>)
- [Hierarchy](<Hierarchy>)

### [Implementation metapatterns](<Implementation metapatterns>)

- [Plugins](<Plugins>)
- [Hexagonal Architecture](<Hexagonal Architecture>)
- [Microkernel](<Microkernel>)
- [Mesh](<Mesh>)

### [Analytics](<Analytics>)

- [Comparison of architectural patterns](<Comparison of architectural patterns>)
  - [Sharing functionality or data among services](<Sharing functionality or data among services>)
  - [Pipelines in architectural patterns](<Pipelines in architectural patterns>)
  - [Dependency inversion in architectural patterns](<Dependency inversion in architectural patterns>)
  - [Indirection in commands and queries](<Indirection in commands and queries>)
  - [The multiform read-write separation](<The multiform read-write separation>)
  - [Latency optimizations on the system level](<Latency optimizations on the system level>)
- [Ambiguous patterns](<Ambiguous patterns>)
- [Architecture and product life cycle](<Architecture and product life cycle>)
- [Real-world inspirations for architectural patterns](<Real-world inspirations for architectural patterns>)
- [The heart of software architecture](<The heart of software architecture>)
  - [Cohesers and decouplers](<Cohesers and decouplers>)
  - [Deconstructing patterns](<Deconstructing patterns>)
  - [Choose your own architecture](<Choose your own architecture>)

### [Appendices](<Appendices>)

- [Acknowledgements](<Acknowledgements>)
- [Books referenced](<Books referenced>)
- [Copyright](<Copyright>)
- [Disclaimer](<Disclaimer>)
- [Evolutions of architectures](<Evolutions of architectures>)
  - [Evolutions of a Monolith that lead to Shards](<Evolutions of a Monolith that lead to Shards>)
  - [Evolutions of a Monolith that result in Layers](<Evolutions of a Monolith that result in Layers>)
  - [Evolutions of a Monolith that make Services](<Evolutions of a Monolith that make Services>)
  - [Evolutions of a Monolith that rely on Plugins](<Evolutions of a Monolith that rely on Plugins>)
  - [Evolutions of Shards that share data](<Evolutions of Shards that share data>)
  - [Evolutions of Shards that share logic](<Evolutions of Shards that share logic>)
  - [Evolutions of Layers that make more layers](<Evolutions of Layers that make more layers>)
  - [Evolutions of Layers that help large projects](<Evolutions of Layers that help large projects>)
  - [Evolutions of Layers to improve performance](<Evolutions of Layers to improve performance>)
  - [Evolutions of Layers to gain flexibility](<Evolutions of Layers to gain flexibility>)
  - [Evolutions of Services that restructure services](<Evolutions of Services that restructure services>)
  - [Evolutions of Services that add layers](<Evolutions of Services that add layers>)
  - [Evolutions of a Pipeline](<Evolutions of a Pipeline>)
  - [Evolutions of a Middleware](<Evolutions of a Middleware>)
  - [Evolutions of a Shared Repository](<Evolutions of a Shared Repository>)
  - [Evolutions of a Proxy](<Evolutions of a Proxy>)
  - [Evolutions of an Orchestrator](<Evolutions of an Orchestrator>)
  - [Evolutions of a Sandwich](<Evolutions of a Sandwich>)
- [Format of a metapattern](<Format of a metapattern>)
- [Glossary](<Glossary>)
- [History of changes](<History of changes>)
- [Index of patterns](<Index of patterns>)

| \<\< [Index of patterns](<Index of patterns>) |  | [Introduction](<Introduction>) \>\> |
| --- | --- | --- |