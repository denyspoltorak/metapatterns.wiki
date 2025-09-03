# Architectural Patterns Wiki

This site has multiple goals:

1. #### Become a wiki of architectural patterns

   There are many patterns. I invested over a year into collecting architectural patterns and styles that relate to the structure of a system. 

   You will find here [*Microservices*](<Services#Microservices>) and [*Microkernel*](<Microkernel>) but not [*Test-Driven Development*](https://herbertograca.com/2018/08/27/distillation-of-tdd-where-did-it-all-go-wrong/) (which is a methodology pattern) or [*Dead Letter Channel*](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html) (a communication pattern).

2. #### Show that patterns make a hierarchy

   There are way too many patterns. Therefore some of them are similar, as there are only so many different things a human mind can invent. This wiki groups patterns according to their structure and function, and describes specific features, use cases, benefits and drawbacks for each group of patterns as a whole to outline the big picture and avoid repetition. 

   For example, [*Scatter-Gather* and *MapReduce*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) are almost identical (*Scatter-Gather* lacks the Reduce step) while their relation to [*Saga*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) is more remote but still traceable (each of the three patterns coordinates components of a system).

3. #### Provide an intuitive way to study patterns

   Having patterns arranged into a hierarchy greatly reduces the amount of information one must remember to learn a new pattern as it differs from others in its group in minor details.

   Also, if we can enumerate patterns and see how they relate to each other, then we can [compare them](<Comparison of architectural patterns>) and even spot empty spaces in our knowledge - which is how I discovered [*Polyglot Persistence*](<Polyglot Persistence>).

Places to start:

* [Index of patterns](<Appendix I. Index of patterns>)
* [Diagrams and notation](<About this book#diagrams>)
* [The underlying theory](<Metapatterns>)

You can download it as a book from [GitHub](https://github.com/denyspoltorak/metapatterns) or [Leanpub](https://leanpub.com/metapatterns) (which also features a few testimonials and a detailed table of contents). The work is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

Any help with the content, including adding new patterns and correcting the ones already described, is appreciated.

## Table of Contents:

### [Introduction](<Introduction>)

- [About this book](<About this book>)
- [Metapatterns](<Metapatterns>)

### [Part 1. Foundations](<Part 1. Foundations>)

- [Modules and complexity](<Modules and complexity>)
- [Forces, asynchronicity, and distribution](<Forces, asynchronicity, and distribution>)
- [Four kinds of software](<Four kinds of software>)
- [Arranging communication](<Arranging communication>)
  - [Programming and architectural paradigms](<Programming and architectural paradigms>)
  - [Orchestration](<Orchestration>)
  - [Choreography](<Choreography>)
  - [Shared data](<Shared data>)
  - [Comparison of the options](<Comparison of the options>)

### [Part 2. Basic Metapatterns](<Part 2. Basic Metapatterns>)

- [Monolith](<Monolith>)
- [Shards](<Shards>)
- [Layers](<Layers>)
- [Services](<Services>)
- [Pipeline](<Pipeline>)

### [Part 3. Extension Metapatterns](<Part 3. Extension Metapatterns>)

- [Middleware](<Middleware>)
- [Shared Repository](<Shared Repository>)
- [Proxy](<Proxy>)
- [Orchestrator](<Orchestrator>)
- [Combined Component](<Combined Component>)

### [Part 4. Fragmented Metapatterns](<Part 4. Fragmented Metapatterns>)

- [Layered Services](<Layered Services>)
- [Polyglot Persistence](<Polyglot Persistence>)
- [Backends for Frontends (BFF)](<Backends for Frontends (BFF)>)
- [Service-Oriented Architecture (SOA)](<Service-Oriented Architecture (SOA)>)
- [Hierarchy](<Hierarchy>)

### [Part 5. Implementation Metapatterns](<Part 5. Implementation Metapatterns>)

- [Plugins](<Plugins>)
- [Hexagonal Architecture](<Hexagonal Architecture>)
- [Microkernel](<Microkernel>)
- [Mesh](<Mesh>)

### [Part 6. Analytics](<Part 6. Analytics>)

- [Comparison of architectural patterns](<Comparison of architectural patterns>)
  - [Sharing functionality or data among services](<Sharing functionality or data among services>)
  - [Pipelines in architectural patterns](<Pipelines in architectural patterns>)
  - [Dependency inversion in architectural patterns](<Dependency inversion in architectural patterns>)
  - [Indirection in commands and queries](<Indirection in commands and queries>)
- [Ambiguous patterns](<Ambiguous patterns>)
- [Architecture and product life cycle](<Architecture and product life cycle>)
- [Real-world inspirations for architectural patterns](<Real-world inspirations for architectural patterns>)
- [The heart of software architecture](<The heart of software architecture>)
  - [Cohesers and decouplers](<Cohesers and decouplers>)
  - [Deconstructing patterns](<Deconstructing patterns>)
  - [Choose your own architecture](<Choose your own architecture>)

### [Part 7. Appendices](<Part 7. Appendices>)

- [Appendix A. Acknowledgements.](<Appendix A. Acknowledgements>)
- [Appendix B. Books referenced.](<Appendix B. Books referenced>)
- [Appendix C. Copyright.](<Appendix C. Copyright>)
- [Appendix D. Disclaimer.](<Appendix D. Disclaimer>)
- [Appendix E. Evolutions.](<Appendix E. Evolutions>)
  - [Monolith: to Shards](<Monolith: to Shards>)
  - [Monolith: to Layers](<Monolith: to Layers>)
  - [Monolith: to Services](<Monolith: to Services>)
  - [Monolith: to Plugins](<Monolith: to Plugins>)
  - [Shards: share data](<Shards: share data>)
  - [Shards: share logic](<Shards: share logic>)
  - [Layers: make more layers](<Layers: make more layers>)
  - [Layers: help large projects](<Layers: help large projects>)
  - [Layers: improve performance](<Layers: improve performance>)
  - [Layers: gain flexibility](<Layers: gain flexibility>)
  - [Services: add or remove services](<Services: add or remove services>)
  - [Services: add layers](<Services: add layers>)
  - [Pipeline:](<Pipeline:>)
  - [Middleware:](<Middleware:>)
  - [Shared Repository:](<Shared Repository:>)
  - [Proxy:](<Proxy:>)
  - [Orchestrator:](<Orchestrator:>)
  - [Combined Component:](<Combined Component:>)
- [Appendix F. Format of a metapattern.](<Appendix F. Format of a metapattern>)
- [Appendix G. Glossary.](<Appendix G. Glossary>)
- [Appendix H. History of changes.](<Appendix H. History of changes>)
- [Appendix I. Index of patterns.](<Appendix I. Index of patterns>)


| \<\< [Appendix I\. Index of patterns\.](<Appendix I. Index of patterns>) |  | [Introduction](<Introduction>) \>\> |
| --- | --- | --- |


