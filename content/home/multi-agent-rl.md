+++
weight = 4
+++

{{% vertical start %}}
{{% slide background-image="background-marl.jpg" background-opacity="0.22" background-color="#132638" %}}

# Multi-agent reinforcement learning

---

# Reinforcement learning

{{% col class="r-stack" %}}
{{< image height=29 src="/rl-1.png" >}}
{{% fragment index="0" %}}
{{< image height=29 src="/rl-2.png" >}}
{{% /fragment %}}
{{% fragment index="1" %}}
{{< image height=29 src="/rl-3.png" >}}
{{% /fragment %}}
{{% /col %}}

{{% row %}}
{{% fragment index="2" class="col" %}}
#### DQN on Atari
{{< talk-video "TmPfTpjtdgg" "DQN on Atari" >}}
{{% /fragment %}}

{{% fragment index="2" class="col" %}}
#### AlphaZero
{{< talk-video "7L2sUGcOgh0" "AlphaZero" >}}
{{% /fragment %}}

{{% fragment index="2" class="col" %}}
#### Hide-and-seek
{{< talk-video "kopoLzvh5jY" "Hide-and-seek" >}}
{{% /fragment %}}
{{% /row %}}

---

# Single-agent and multi-agent learning

Multiple agents learn policies to maximise long-term rewards while interacting in a shared environment.

{{% row %}}
{{% col %}}
#### Single agent
{{< image height=30 src="/single-agent.png" >}}
{{% /col %}}
{{% fragment class="col" %}}
#### Multiple agents
{{< image height=30 src="/multi-agent.png" >}}
{{% /fragment %}}
{{% /row %}}

---

# Multi-agent tasks

{{% row %}}
{{% fragment class="col" %}}
### Cooperative
{{< image height=30 src="/cooperative.jpg" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Competitive
{{< image height=30 src="/competitive.jpg" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Mixed
{{< image height=30 src="/mixed.jpg" >}}
{{% /fragment %}}
{{% /row %}}

---

# Cooperative tasks

{{% row %}}
{{% col %}}
### Homogeneous agents

- Agents have the same capabilities and can share a policy.
- Policy sharing is common in swarm-like systems.
{{% /col %}}
{{% fragment class="col" %}}
### Heterogeneous agents

- Agents can have different capabilities and policies.
- Their policies serve a shared objective.
{{% /fragment %}}
{{% /row %}}

---

# Training and execution

{{% row %}}
{{% fragment class="col" %}}
#### Centralised training and execution
{{< image height=30 src="/learning-scheme-clce.jpg" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
#### Decentralised training and execution
{{< image height=30 src="/learning-scheme-dtde.jpg" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
#### Centralised training, decentralised execution
{{< image height=30 src="/learning-scheme-ctde.jpg" >}}
{{% /fragment %}}
{{% /row %}}

{{% vertical end %}}
