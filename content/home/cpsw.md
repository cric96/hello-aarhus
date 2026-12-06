+++
weight = 1
+++
{{% vertical start %}}

{{% slide background-iframe="boids.html" %}}

# Cyber-physical swarms
### Swarm behaviour and cyber-physical interaction {.accent}

---

# What makes a cyber-physical swarm?

{{% row %}}
{{% fragment class="col" %}}
#### Networked agents
{{< image height="30" src="/network.png" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
#### Cyber-physical systems
{{< image height="30" src="/cps.png" >}}
{{% /fragment %}}
{{% fragment class="col" %}}
#### Collective behaviour
{{< image height="30" src="/ci.png" >}}
{{% /fragment %}}

{{% /row %}}

---

# Why study cyber-physical swarms?

{{% frag-list kind=ul %}}

{{% frag-li %}} Pervasive and ubiquitous computing {{% /frag-li %}}
{{% frag-li %}} Already relevant to today’s systems {{% /frag-li %}}
{{% frag-li %}} Conventional engineering approaches need to account for collective behaviour {{% /frag-li %}}
{{% /frag-list %}}

---

# Examples


{{% row %}}
{{% fragment class="col" %}}
### Swarm robotics
{{< image height="30" src="/swarm.jpg">}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Crowd engineering
{{< image height="30" src="/crowd.png">}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Smart cities
{{< image height="30" src="/smart-city.jpg">}}
{{% /fragment %}}
{{% /row %}}

---

# Engineering goals and challenges
{{% frag-list kind=ul %}}
{{% frag-li %}} ### Goals {.highlight}
{{% /frag-li %}}
  {{% frag-list kind=ul %}}
  {{% frag-li %}} Robust collective behaviour {{% /frag-li %}}
  {{% frag-li %}} Self-organising behaviour {{% /frag-li %}}
  {{% frag-li %}} Separate functional and non-functional concerns {{% /frag-li %}}
  {{% /frag-list %}}
{{% frag-li %}} ### Challenges {.highlight} {{% /frag-li %}}
  {{% frag-list kind=ul %}}

  {{% frag-li %}} Distributed control {{% /frag-li %}}
  {{% frag-li %}} Failures {{% /frag-li %}}
  {{% frag-li %}} Translate global goals into local rules {{% /frag-li %}}
  {{% frag-li %}} Uncertainty {{% /frag-li %}}
  {{% /frag-list %}}
{{% /frag-list %}}

---


# Inspiration from nature

{{% row %}}

{{% fragment class="col" %}}
{{< talk-video "IpKL-URul2I" "Ants" >}}
###  {{< highlight c="Ants" >}}
{{% /fragment %}}

{{% fragment class="col" %}}
{{< talk-video "UNroEwFxh6I" "Bees" >}}
### {{< highlight c="Bees" >}}
{{% /fragment %}}

{{% fragment class="col" %}}
{{< talk-video "B6M_XgiONoo" "Schooling fish" >}}
### {{< highlight c="Schooling fish" >}}
{{% /fragment %}}

{{% /row %}}

---

# Engineering artificial swarms
{{% frag-list kind=ul %}}
{{% frag-li %}} ### Model {.highlight} {{% /frag-li %}}
{{% frag-list kind=ul %}}
{{% frag-li %}} **How do we model system dynamics?** {{% /frag-li %}}
{{% frag-list kind=ul %}}
{{% frag-li %}} Homogeneous behaviour {{% /frag-li %}}
{{% frag-li %}} Interactions with neighbours or through the environment {{% /frag-li %}}
{{% frag-li %}} Proactive execution {{% /frag-li %}}
{{% /frag-list %}}
{{% /frag-list %}}
{{% frag-li %}} ### Programming abstractions {.highlight} {{% /frag-li %}}
{{% frag-list kind=ul %}}
{{% frag-li %}} **How do we specify collective behaviour?** {{% /frag-li %}}
{{% frag-list kind=ul %}}
{{% frag-li %}} Predictable emergent behaviour {{% /frag-li %}}
{{% frag-li %}} Composable abstractions {{% /frag-li %}}
{{% /frag-list %}}

{{% /frag-list%}}
{{% frag-li %}} ### Simulation {.highlight} {{% /frag-li %}}
{{% frag-list kind=ul %}}
{{% frag-li %}} **How do we verify collective programs?** {{% /frag-li %}}
{{% /frag-list %}}
{{% /frag-list %}}

{{% vertical end %}}
