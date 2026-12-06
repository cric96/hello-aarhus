+++
weight = 5
+++

{{% vertical start %}}

# Collective program sketching
### Aggregate computing with hysteretic Q-learning {.accent}

<p class="reference">G. Aguzzi et al., <cite>Towards Reinforcement Learning-based Aggregate Computing</cite></p>

---

# Learning the missing behaviour

{{%row%}}
{{%fragment%}}
{{< image height=30 src="/synthesis-1.png"  >}}
#### Aggregate program
{{%/fragment%}}

{{%fragment%}}
{{< image height=30 src="/synthesis-2.png"  >}}
#### Leave environment-dependent behaviour unspecified
{{%/fragment%}}

{{%fragment%}}

{{< image height=30 src="/synthesis-3.png"  >}}
#### Learn that behaviour from experience
{{%/fragment%}}

{{%/row%}}

---

# Revised execution model

{{% col class="r-stack" %}}
{{% fragment class="fade-in" index="0" %}}
{{< image height=42 src="/structure-revised-1.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="1" %}}
{{< image height=42 src="/structure-revised-2.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="2" %}}
{{< image height=42 src="/structure-revised-3.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="3" %}}
{{< image height=42 src="/structure-revised-4.png" >}}
{{% /fragment %}}
{{% /col %}}

---

# Learning setup

{{% row %}}
{{% fragment class="col" index="0" %}}
{{%accent c="**Multiple agents**" %}}
{{% /fragment %}}

{{% fragment class="col" index="1" %}}
{{%accent c="**Homogeneous behaviour**" %}}
{{% /fragment %}}

{{% fragment class="col" index="2" %}}
{{%accent c="**Centralised training, decentralised execution**" %}}
{{% /fragment %}}
{{% /row %}}

{{% col class="r-stack" %}}
{{% fragment class="fade-in" index="0" %}}
{{< image height=38 src="/algorithm-learning-1.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="1" %}}
{{< image height=38 src="/algorithm-learning-2.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="2" %}}
{{< image height=38 src="/algorithm-learning-3.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="3" %}}
{{< image height=38 src="/algorithm-learning-4.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="4" %}}
{{< image height=38 src="/algorithm-learning-5.png" >}}
{{% /fragment %}}
{{% /col %}}

---

# Case study
## Improving gradient cast {.accent}

{{% frag-list kind="ul" %}}
{{% frag-li %}} Gradient cast is a building block for collective behaviour {{% /frag-li %}}
{{% frag-list kind="ul" %}}
{{% frag-li %}} Information dissemination {{% /frag-li %}}
{{% frag-li %}} Team formation {{% /frag-li %}}
{{% frag-li %}} Higher-level coordination patterns {{% /frag-li %}}
{{% /frag-list %}}
{{% frag-li %}} Behaviour depends on environmental dynamics {{% /frag-li %}}
{{% frag-list kind="ul" %}}
{{% frag-li %}} Challenges include abrupt output changes, slow rising and high node mobility  {{% /frag-li %}}
{{% frag-li %}} A common approach is to use task-specific heuristics {{% /frag-li %}}
{{% /frag-list %}}
{{% /frag-list %}}

---

# Preliminary result
## Addressing the slow-rising problem {.accent}
{{%frag-list kind="ul"%}}
{{%frag-li%}} {{%accent c="**State**"%}}: a window of neighbours’ outputs {{%/frag-li%}}
{{%frag-li%}} {{%accent c="**Actions**"%}}: decrease or increase output {{%/frag-li%}}
{{%frag-li%}} {{%accent c="**Reward**"%}}: 0 when the output matches the oracle, −1 otherwise {{%/frag-li%}}
{{%/frag-list%}}
{{%fragment%}}
{{< image height=40 src="/output-many-nodes.png" >}}
{{%/fragment%}}


---

# Efficient collective computation
### Distributed scheduling with Q-learning {.accent}

<p class="reference">G. Aguzzi et al., <cite>Addressing Collective Computations Efficiency: Towards a Platform-level Reinforcement Learning Approach</cite></p>

---

# Adaptive local scheduling
{{% frag-list kind="ul" %}}
{{% frag-li "fade-in" "0" %}} Devices can execute rounds asynchronously. {{% /frag-li %}}
{{% frag-li "fade-in" "1" %}} A periodic scheduler triggers rounds at fixed intervals. {{% /frag-li %}}
{{% frag-li "fade-in" "2" %}} [Time-fluid coordination](https://lmcs.episciences.org/8755) makes round scheduling programmable.   {{% /frag-li %}}
{{% frag-li "fade-in" "3" %}} A reinforcement learning agent adjusts each device’s schedule. {{% /frag-li %}}
{{% /frag-list %}}

---

# Scheduling objectives
{{% frag-list kind="ul" %}}
{{% frag-li "fade-in" %}} Reduce power consumption across the network. {{% /frag-li %}}
{{% frag-li "fade-in" %}} Shorten convergence time. {{% /frag-li %}}
{{% frag-li "fade-in" %}} Balance the two objectives. {{% /frag-li %}}
{{% frag-list kind="ul" %}}
{{% frag-li %}} Tune the trade-off between convergence speed and power consumption. {{% /frag-li %}}
{{% /frag-list %}}
{{% /frag-list %}}


---

# Case study
### Power consumption of self-stabilising building blocks {.accent}

{{% frag-list kind="ul" %}}
{{%frag-li%}} {{%accent c="**State**"%}}: rate of change of the local output {{%/frag-li%}}
{{%frag-li%}} {{%accent c="**Actions**"%}}: time until the next round {{%/frag-li%}}
{{%frag-li%}} {{%accent c="**Reward**"%}}: near 0 when the output is stable, −1 otherwise  {{%/frag-li%}}
{{% /frag-list %}}


{{% fragment class="col" %}}
#### Results {.highlight}
{{< image height=30 src="/image-rl-500-plain.png" >}}
{{% /fragment %}}


---

# Open challenges

{{%frag-list kind="ul"%}}
{{%frag-li%}} Assigning credit to individual agents {{%/frag-li%}}
{{%frag-li%}} Balancing competing objectives {{%/frag-li%}}
{{%frag-li%}} Encoding state when neighbourhoods change {{%/frag-li%}}
{{%frag-li%}} Learning with partial observations {{%/frag-li%}}

{{%/frag-list%}}

{{% vertical end %}}

---

{{% slide background-iframe="waves-thanks.html" background-color="#132638" background-opacity="0.72" %}}

# Thank you {.white-text }
