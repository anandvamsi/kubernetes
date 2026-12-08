# ChaosEngineering

Chaos engineering: Building resilient Kubernetes systems
Chaos engineering helps organisations understand how systems behave during unexpected failures by intentionally introducing controlled disruptions and analysing the response. Popularised by Netflix through its backend reliability experiments, the approach focuses on improving system resilience and maintaining consistent performance.

The process involves defining the system’s steady state and then introducing controlled failures, such as shutting down nodes, deleting pods, increasing traffic, adding latency or creating resource constraints. For example, if an application runs across 10 nodes, teams may intentionally take down two nodes to observe how the system responds. 
By comparing performance before and after the failure, organisations can identify weaknesses and improve reliability. Tools such as Netflix’s Monkey are used to simulate these failure scenarios.

Although chaos engineering requires additional resources, infrastructure and skilled teams, it has become increasingly important with the adoption of microservices and distributed architectures. 
Organisations use it to prepare for unpredictable traffic spikes and large-scale events such as Big Billion Days, Great Indian Festival sales or high-demand streaming events. Platforms such as Hotstar have benefited from similar reliability practices to deliver smoother experiences during major live events
