# Part 6\. Analytics

This part is dedicated to analyzing the architectural metapatterns, for if this book’s taxonomy of patterns is a step forward from the state of the art, it should bear fruits for us to pick\.

I had no time to research every idea collected while the book was being written and its individual chapters published for feedback\. A few of those pending topics, which may make additional chapters in the future, are listed below:

- Some architectural patterns \(_CQRS_, _Cache_, _Microservices_, etc\.\) appear under multiple metapatterns\. Each individual case makes a story of its own, teaching about both the needs of software systems and uses of metapatterns\.
- There are different ways to split a component into subcomponents: [_Layers of Services_](../Part_4_Fragmented_Metapatterns/Service_Oriented_Architecture_SOA_.md#serviceoriented-architecture-soa) differ from [_Layered Services_](../Part_4_Fragmented_Metapatterns/Layered_Services.md#layered-services)\. This should be investigated\.
- An architectural quality may depend on the structure of the system\. For example, a client request may be split into three subrequests to be processed sequentially or in parallel, depending on the topology \(e\.g\. [_Pipeline_](../Part_2_Basic_Metapatterns/Pipeline.md#pipeline), [_Orchestrated Services_](../Part_3_Extension_Metapatterns/Orchestrator.md#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scattergather-mapreduce) or [_Replicas_](../Part_2_Basic_Metapatterns/Shards.md#persistent-copy-replica)\), thus it is topology which defines latency\. We can even draw formulas like:
  - L = L1 \+ L2 \+ L3 for _Pipeline_, 
  - L = MAX\(L1, L2, L3\) for _Orchestrated Services_ which run in parallel,
  - L = MIN\(L1, L2, L3\) for _Replicas_ with [_Request Hedging_](https://grpc.io/docs/guides/request-hedging/)\.


Other smaller topics that I was able to look into made the following chapters:

