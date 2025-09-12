The patterns that involve *orchestration* \([*API Gateway*](<Combined Component#api-gateway>), [*Event Mediator*](<Combined Component#event-mediator>), [*Enterprise Service Bus*](<Combined Component#enterprise-service-bus-esb>)\) may allow for [most of the evolutions](<Evolutions of an Orchestrator>) of the [*Orchestrator*](<Orchestrator>) metapattern by deploying multiple versions of the *Combined Component* that differ in their orchestration logic\. There is also a special evolution:

- Replace the *Combined Component* with several specialized ones


## Divide into specialized layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Multifunctional_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Multifunctional_%20Split.png" alt="Multifunctional: Split" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Layers](<Layers>)\.

<ins>Goal</ins>: break out of *vendor lock\-in* \[[DDD](<Appendix B. Books referenced#ddd>)\], gain flexibility\.

<ins>Prerequisite</ins>: you have lots of free time\.

If you feel that the *Combined Component* which your system relies on does not cover all your needs, or is too expensive, or unstable, then you may want to get rid of it by replacing it with generic single\-purpose tools or a homebrewed implementation that will always adapt to your circumstances\.

<ins>Pros</ins>:

- It’s free\.
- You’ll own your code\.
- Anything you write will fit your needs for as long as you spend time supporting it\.


<ins>Cons</ins>:

- Takes lots of work\.
- Performance may become worse because there will be more components on the requests’ path and also because the industry\-grade framework that you used could have been highly optimized\.


| \<\< [Evolutions of an Orchestrator](<Evolutions of an Orchestrator>) | ^ [Appendix E\. Evolutions\.](<Appendix E. Evolutions>) ^ | [Appendix F\. Format of a metapattern\.](<Appendix F. Format of a metapattern>) \>\> |
| --- | --- | --- |


