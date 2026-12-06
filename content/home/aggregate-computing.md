
+++
weight = 2
+++

{{% vertical start %}}

{{% slide background-iframe="waves.html" background-color="#132638" background-opacity="0.72" %}}

# Aggregate computing
### Programming collective behaviour

---

# Aggregate computing at a glance
Aggregate computing uses functional programs to express self-organising collective behaviour in terms of local interactions.


{{% row %}}

{{% fragment class="col" %}}
### Computational fields {.accent}
{{< image height=28 src="/ac.png"  >}}
{{% /fragment %}}

{{% fragment class="col" %}}
### Field calculus {.accent }
{{< image height=28 src="/high-level-examples.png"  >}}
{{% /fragment %}}

{{% fragment class="col" %}}
### Composable APIs {.accent }
{{< image height=28 src="/full-stack.png"  >}}
{{% /fragment %}}

{{% /row %}}


<p class="reference">J. Beal et al., <cite>Aggregate Programming for the Internet of Things</cite></p>

---

# Computational fields

A distributed data structure over space and time, <math><mi>ϕ</mi><mo>:</mo><mi>D</mi><mo>→</mo><mi>V</mi></math>.
{{% frag-list kind=ul %}}
{{% frag-li %}} An event <math><mo>⟨</mo><mi>δ</mi><mo>,</mo><mi>t</mi><mo>,</mo><mi>p</mi><mo>⟩</mo></math> records device <math><mi>δ</mi></math> firing at time <math><mi>t</mi></math> and position <math><mi>p</mi></math>. {{% /frag-li %}}
{{% frag-li %}} **Event domain** <math><mi>D</mi></math> represents a coherent set of events, with bounded device motion. {{% /frag-li %}}
{{% frag-li %}} **Field values** <math><mi>V</mi></math> can represent any data type. {{% /frag-li %}}
{{% /frag-list %}}

{{% row %}}
{{% fragment class="col" %}}
### Constant
{{< image height=20 src="/constant.png"  >}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Sensor inputs
{{< image height=20 src="/sensor.png"  >}}
{{% /fragment %}}
{{% fragment class="col" %}}
### Actuator outputs
{{< image height=20 src="/actuation.png"  >}}
{{% /fragment %}}

{{% /row %}}

---

# Field calculus constructs
Each construct transforms a computational field.
{{% row %}}
{{% fragment class="col" %}}
**Field evolution**
{{< image height=30 src="/rep.gif"  >}}
```scala
def rep[X](init: => X)(evolution: X => X): X
```
{{% /fragment %}}
{{% fragment class="col" %}}
**Neighbourhood interaction**
{{< image height=30 src="/nbr-foldhood.png"  >}}
```scala
def nbr[X](query: => X): X
def foldhood[X]
  (init: => X)
  (accumulator: (X, X) => X)
  (query: => X): X
```
{{% /fragment %}}
{{% fragment class="col" %}}
**Domain partitioning**

{{< image height=30 src="/branch.png"  >}}
```scala
def branch[X]
  (condition: Boolean)
  (th: => X)
  (el: => X): X
```
{{% /fragment %}}
{{% /row %}}

{{% fragment %}} Space-time universality and a global interpretation of local computation {{% /fragment %}}

---

# Execution model
Devices repeatedly execute local **rounds**.
{{% row %}}
{{% col %}}
{{% frag-list kind="ol" %}}
{{% frag-li "fade-in" "0" %}}
#### Read the context {.highlight}
- Sensor readings
- Neighbour messages

{{% /frag-li %}}

{{% frag-li "fade-in" 1 %}}
#### Evaluate the program {.highlight}
-  Produce an **export**
{{% /frag-li %}}
{{% frag-li "fade-in" 2 %}}
#### Act and communicate {.highlight}
- Share the **export**
- Actuator outputs
{{% /frag-li %}}
{{% /frag-list %}}
{{% /col %}}
{{% col class="r-stack" %}}

{{% fragment class="fade-in" index="0" %}}
{{< image height=30 src="/execution-steps-0.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="1" %}}
{{< image height=30 src="/execution-steps-1.png" >}}
{{% /fragment %}}
{{% fragment class="fade-in" index="2" %}}
{{< image height=30 src="/execution-steps-2.png" >}}
{{% /fragment %}}

{{% /col %}}
{{% /row %}}

---

# Collective patterns

{{% row %}}
{{% fragment class="col" %}}
#### Gradient Cast
{{< image height=30 src="/network-downstream2.png"  >}}
Broadcast information from source nodes
{{% /fragment %}}

{{% fragment class="col" %}}
#### Data collection
{{< image height=30 src="/network-upstream.png"  >}}
Collect data at sink nodes
{{% /fragment %}}

{{% fragment class="col" %}}
#### Sparse choice
{{< image height=30 src="/network-candidates.png"  >}}
Distributed leader election
{{% /fragment %}}

{{% /row %}}

{{% fragment %}} Self-organising building blocks {{% /fragment %}}

---

# Aggregate computing in practice

{{% row %}}
{{% fragment class="col" %}}
#### Crowd engineering
{{% highlight c="High-level API" %}}
{{< talk-video "606ObQwQuaE" "Crowd engineering" >}}
{{% /fragment %}}

{{% fragment class="col" %}}
#### Resilient distributed sensing
{{% highlight c="SCR pattern" %}}
{{< talk-video "1RzAwaGKspg" "Resilient distributed sensing" >}}
{{% /fragment %}}

{{% fragment class="col" %}}

#### Concurrent activities
{{% highlight c="Aggregate processes" %}}
{{< talk-video "nWLaglM0EkY" "Concurrent activities" >}}
{{% /fragment %}}

{{% /row %}}

---

# Tools and guarantees
{{% frag-list kind="ul" %}}

{{% frag-li %}} **Tools for implementation and prototyping** {{% /frag-li %}}
{{% frag-list kind="ul" %}}
{{% frag-li %}} Programming languages: [ScaFi](https://scafi.github.io/), [Protelis](http://protelis.github.io/), [FCPP](https://fcpp.github.io/) {{% /frag-li %}}
{{% frag-li %}} Simulation: [Alchemist](http://alchemistsimulator.github.io/) {{% /frag-li %}}
{{% frag-li %}} Rapid prototyping: [Playground](https://scafi.github.io/web) {{% /frag-li %}}

{{% /frag-list %}}
{{% frag-li %}} **Formal results** {{% /frag-li %}}
{{% frag-list kind="ul" %}}
{{% frag-li %}} [Self-stabilisation](https://ieeexplore.ieee.org/document/7306598) {{% /frag-li %}}
{{% frag-li %}} [Time-space universality](https://link.springer.com/chapter/10.1007/978-3-319-92408-3_1) {{% /frag-li %}}
{{% frag-li %}} [Eventual consistency](https://ieeexplore.ieee.org/abstract/document/7774387/) {{% /frag-li %}}

{{% /frag-list %}}
{{% /frag-list %}}

{{% vertical end %}}
