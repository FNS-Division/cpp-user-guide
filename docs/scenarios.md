# Scenarios

The tool provides built-in connectivity scenarios to guide the analysis. Each scenario corresponds to a specific objective for connectivity planners or policymakers. For example, minimising deployment costs, maximising the number of users reached, or maximising operator revenues.

The choice of scenario determines which technology is assigned to connect each POI, and therefore drives the cost and revenue outputs of the model. Scenarios can be configured with or without a budget constraint: without a budget, all POIs are connected; with a budget, the model must prioritise which POIs to connect given the available funds. Users should select the scenario that best matches their objectives.

## Overall approach

Each scenario involves solving a technology assignment problem: determining which technology should be assigned to each Point of Interest (POI). This problem is formulated as a linear optimization model, in which an objective function is maximised subject to a set of constraints.

While the specific objectives and constraints vary between scenarios, the overall optimization process follows the same sequence of steps, as illustrated in the flowchart below.

_Figure: Solving a technology assignment problem_

![scenario](diagrams/scenarios-generic.drawio.svg)

**1. Estimate demand.** The required throughput at each POI is estimated by the demand analysis (see the [Models](models.md) section). Demand informs the assignment in two ways: it influences which technology is best suited to a POI, since technologies differ in the throughput they can deliver, and higher throughput drives higher costs, which are a key factor in certain scenarios.

**2. Assess technology feasibility.** Not every technology can serve every POI. Each technology is evaluated against the conditions required for it to be viable at a given location. For example, cellular is only feasible if the POI falls within the coverage area of a cell site. This step determines the set of candidate technologies available for each POI.

**3. Solve the optimization.** Finally, the objective function and constraints are formulated and solved to find the optimal assignment, which determines the technology to be used at each POI. The objectives and constraints specific to each scenario are described in the sections that follow.

### General notations 

We first introduce some notation. Throughout, we use the following indices, parameters, and decision variables:

$$
\begin{aligned}
i &\in \{1, \ldots, N\} && \text{Points of Interest} \\
tech &\in \{\text{fibre},\, \text{cellular},\, \text{p2p},\, \text{satellite}\} && \text{available technologies} \\
r &\in \mathbb{R} && \text{discount rate} \\
X_{i,\,tech} &=
\begin{cases}
1 & \text{if technology } tech \text{ is selected for POI } i \\
0 & \text{otherwise}
\end{cases}
\end{aligned}
$$

The decision variables \(X_{i,\,tech}\) are binary: each indicates whether a given technology is assigned to a given POI.

Each POI can be served by at most one technology. This is enforced by requiring that, for every POI \(i\), the assignment variables sum to no more than one across all technologies:

$$
\sum_{tech} X_{i,\,tech} \leq 1 \qquad \forall\, i \in \{1, \ldots, N\}
$$

### Objective function

Every scenario maximises a weighted combination of two objectives. The **primary objective**, \(f_{\text{primary}}\), is scenario-specific (e.g. minimizing cost) and is defined in each scenario's section below. The **secondary objective**, \(f_{\text{capacity}}\), is common to all scenarios: it rewards assignments in which a POI is served by a technology capable of meeting its throughput requirement. It acts as a tie-breaker, nudging the solution toward better capacity satisfaction among assignments that are otherwise comparable under the primary objective.

The capacity objective counts the POIs whose assigned technology can meet their demand. For each POI \(i\) and technology \(tech\), let \(c_{i,\,tech}\) indicate whether that technology's maximum throughput is sufficient:

$$
c_{i,\,tech} =
\begin{cases}
1 & \text{if } Q_i \leq \mathtt{max\_throughput}_{tech} \\
0 & \text{otherwise}
\end{cases}
$$

where \(Q_i\) is the required throughput at POI \(i\) and \(\mathtt{max\_throughput}_{tech}\) is the technology's maximum throughput, set in its model parameters (e.g. `fiber_max_mbps`; see the [Models](models.md) section). The capacity objective is then the number of POIs assigned a technology that satisfies their demand:

$$
f_{\text{capacity}} = \sum_{i}\sum_{tech} c_{i,\,tech} \, X_{i,\,tech}
$$

#### Rescaling and combining the objectives

The two objectives are measured in different units (e.g. US dollars for cost, a count of POIs for capacity), so they cannot be combined directly. Each is first rescaled to a common \([0, 1]\) range using min–max normalization. The minimum and maximum attainable values of each objective are found by solving the optimization once for each objective in isolation, subject to the same constraints:

$$
\tilde{f} = \frac{f - f_{\min}}{f_{\max} - f_{\min}}
$$

The two rescaled objectives are then combined into a single weighted objective, which is what the model maximises:

$$
f = w_{\text{primary}} \, \tilde{f}_{\text{primary}} + w_{\text{capacity}} \, \tilde{f}_{\text{capacity}}
$$

The weights \(w_{\text{primary}} = 0.75\) and \(w_{\text{capacity}} = 0.25\) were chosen based on desk research and sensitivity analysis. The larger weight on the primary objective ensures it drives the assignment, while the capacity term serves only to break ties between solutions of comparable primary value.

### Additional constraints for fibre paths

Fibre connections form a physical network, and each individual fibre segment is subject to a maximum connection distance (see `max_connection_distance`). This is what creates dependencies between POIs. Consider a POI \(c\) that is too far from the nearest fibre node to be connected directly, but is within range of a closer POI \(b\). POI \(c\) can still be reached by routing fibre to \(b\) first and then extending a short segment from \(b\) to \(c\), each segment individually respecting the distance limit, even though the direct distance from the fibre node to \(c\) does not. In this arrangement \(b\) acts as a relay: \(c\) can be assigned fibre only if \(b\) is also assigned fibre, since without \(b\) there is no in-range path to \(c\).

This dependency is enforced with a linking constraint. For each such pair, where \(c\) depends on relay \(b\):

$$
X_{c,\,\text{fibre}} \leq X_{b,\,\text{fibre}}
$$

The inequality captures the required logic: if \(b\) is not assigned fibre (\(X_{b,\,\text{fibre}} = 0\)), then \(X_{c,\,\text{fibre}}\) is forced to 0, so \(c\) cannot take fibre either. If \(b\) is assigned fibre (\(X_{b,\,\text{fibre}} = 1\)), the constraint becomes \(X_{c,\,\text{fibre}} \leq 1\), which is non-binding: \(c\) is then free to take fibre or not.

## Scenario 1: Maximise Operator Net Present Value (NPV)

### Scenario parameters

These are the scenario parameters:

| Description | Example value |
|------------|---------------|
| Budget (USD) | _(none by default; optional)_ |
| Project planning period (years) | 10 |
| Demand per user (Mbps) | 2 |

### Purpose

This scenario takes the perspective of a commercial operator or investor. The goal is to identify the technology assignment that is most financially attractive over the project period — connecting POIs in the way that maximises the net financial return, or, when spending is capped, that generates the most revenue for the available budget.

### Primary objective

The objective is built from the present value of the revenues and costs generated by the technology assignment. Both are computed over the full project planning period (see [Scenario parameters](#scenario-parameters)) and discounted to reflect the time value of money.

Discounting uses the present value interest factor of an annuity (PVIFA), which converts a constant amount received or paid each year over the \(T\)-year planning period into its equivalent value today, at discount rate \(r\):

$$
\text{PVIFA} = \frac{1 - (1 + r)^{-T}}{r}
$$

The present values of revenues and costs follow by applying the PVIFA to the annual revenues and annual costs implied by the assignment:

$$
\text{PV}_{\text{revenues}} = \text{PVIFA} \cdot \sum_{i}\sum_{tech} \rho_{i,\,tech}\, X_{i,\,tech}
\qquad
\text{PV}_{\text{costs}} = \text{PVIFA} \cdot \sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech}
$$

where \(\rho_{i,\,tech}\) is the annual revenue and \(\gamma_{i,\,tech}\) the annual cost of serving POI \(i\) with technology \(tech\) (both derived in the cost-function sections in [Models](models.md)).

The form of the primary objective depends on whether the scenario is run with a budget:

**Without a budget**, the objective is net present value — revenues less costs — so the model seeks the most profitable assignment:

$$
f_{\text{primary}} = \text{PV}_{\text{revenues}} - \text{PV}_{\text{costs}}
$$

**With a budget**, costs are instead handled as a constraint (see below), and the objective is simply to maximise the present value of revenues:

$$
f_{\text{primary}} = \text{PV}_{\text{revenues}}
$$

### Constraints

In addition to the shared constraints (at most one technology per POI, and the fibre relay dependencies) this scenario applies one of the following, depending on the budget setting:

**Without a budget**, every POI must be connected. The model is required to assign a technology to each POI, and the optimization determines only *which* one:

$$
\sum_{tech} X_{i,\,tech} = 1 \qquad \forall\, i
$$

**With a budget**, POIs need not all be connected; instead, total spending may not exceed the budget specified in the [Scenario parameters](#scenario-parameters):

$$
\sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech} \;\cdot\; T \;\leq\; B
$$

Under a budget, the model maximises revenue while respecting this cap, which means it may leave some POIs unconnected when connecting them would not be affordable.

## Scenario 2: Minimise operator total cost of ownership (TCO)

### Scenario parameters

These are the scenario parameters:

| Description | Example value |
|------------|---------------|
| Budget (USD) | _(none by default; optional)_ |
| Project planning period (years) | 10 |
| Demand per user (Mbps) | 2 |

### Purpose

This scenario takes the perspective of an operator or funder whose aim is to connect POIs as cheaply as possible.

Without a budget, the goal is to connect every POI at the lowest possible cost.

When a budget is supplied, POIs do not need to be all connected, and the question the model answers becomes: given the funds available, connect as many POIs as the funds allow, and do so at the lowest cost. This case is resolved in two stages, described under [Constraints](#constraints_1) below.

### Primary objective

The objective is the present value of the total cost of ownership implied by the technology assignment. Revenues play no part in this scenario.

As before, costs are computed over the project planning period (see [Scenario parameters](#scenario-parameters_1)) and discounted to present value using the PVIFA at discount rate \(r\):

$$
\text{PVIFA} = \frac{1 - (1 + r)^{-T}}{r}
$$

$$
\text{PV}_{\text{costs}} = \text{PVIFA} \cdot \sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech}
$$

where \(\gamma_{i,\,tech}\) is the annual cost of serving POI \(i\) with technology \(tech\). The primary objective is to minimise this present value of costs:

$$
\min \; f_{\text{primary}} = \text{PV}_{\text{costs}}
$$

### Constraints

In addition to the shared constraints (at most one technology per POI, and the fibre relay dependencies) this scenario applies one of the following, depending on the budget setting:

**Without a budget**, every POI must be connected:

$$
\sum_{tech} X_{i,\,tech} = 1 \qquad \forall\, i
$$

This constraint is what prevents the trivial empty solution and forces the model to find the least-cost assignment that serves all POIs.

**With a budget**, the connect-all requirement is dropped, and total spending may not exceed the budget specified in the [Scenario parameters](#scenario-parameters_1):

$$
\sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech} \;\cdot\; T \;\leq\; B
$$

Note that the budget applies to total spending over the project period, undiscounted, whereas the objective above is discounted to present value.

The budget alone is not enough to make the scenario meaningful, since spending nothing satisfies any cap. The model therefore first solves a preliminary problem to establish how much coverage the budget can buy: it maximises the number of connected POIs subject to the budget and all other constraints. The resulting optimum becomes a coverage target \(P^{*}\).

The main optimisation then minimises the present value of costs subject to the budget and to a coverage floor:

$$
\sum_{i} Y_i \;\geq\; P^{*}
$$

where \(Y_i\) indicates whether POI \(i\) is connected. The net effect is that, among all assignments reaching the maximum coverage, the model selects the cheapest. The coverage target is also applied to the auxiliary solves used to rescale the objectives (see [Rescaling and combining the objectives](#rescaling-and-combining-the-objectives)).

## Scenario 3: Maximise number of connected users

### Scenario parameters

| Description | Example value |
|------------|---------------|
| Budget (USD) | 1,000,000 |
| Project planning period (years) | 10 |
| Demand per user (Mbps) | 2 |

### Purpose

This scenario takes the perspective of a policymaker working under a fixed budget that is not sufficient to connect every POI. Rather than optimising for financial return, the goal is to maximise social impact: connecting the set of POIs that reaches the largest number of people for the money available.

A budget is required for this scenario to be meaningful. The objective is to reach as many people as possible, so without a spending limit the optimal solution would simply be to connect every POI: there would be no trade-off to resolve. The budget is what creates the scarcity that the scenario is designed to address: when funds are insufficient to connect everything, the model must decide *which* POIs to prioritise, and it does so by favouring those that serve the most people per unit of budget.

### Primary objective

The objective is to maximise the total number of people reached across all connected POIs. Each POI carries an estimated user count from the demand analysis (see the [Models](models.md) section) which is by default the number of people within 1km. The objective sums these counts over the POIs the model chooses to connect:

$$
f_{\text{primary}} = \sum_{i} u_i \, Y_i
$$

where \(u_i\) is the estimated number of users at POI \(i\), and \(Y_i\) indicates whether POI \(i\) is connected (\(Y_i = 1\)) or not (\(Y_i = 0\)).

### Constraints

In addition to the shared constraints (at most one technology per POI, and the fibre relay dependencies) this scenario applies a mandatory budget constraint: total spending may not exceed the budget specified in the scenario parameters above:

$$
\sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech} \;\cdot\; T \;\leq\; B
$$

where \(\gamma_{i,\,tech}\) is the annual cost of serving POI \(i\) with technology \(tech\) (derived in the cost-function sections above), and \(T\) is the project planning period.

The optimisation resolves which POIs to connect so as to reach the greatest population within the budget.

## Scenario 4: Maximise number of connected POIs

### Scenario parameters

| Description | Example value |
|------------|---------------|
| Budget (USD) | 1,000,000 |
| Project planning period (years) | 10 |
| Demand per user (Mbps) | 2 |

### Purpose

This scenario is closely related to Scenario 3, and again takes the perspective of a policymaker working under a fixed budget that cannot connect every POI. The difference lies in what is being maximised: rather than reaching the largest *population*, the goal here is to connect the largest *number of POIs*. Each connected POI counts equally, regardless of how many people it serves.

As in Scenario 3, a budget is required for the scenario to be meaningful. Without a spending limit, the optimal solution would simply be to connect every POI, leaving no trade-off to resolve.

### Primary objective

The objective is to maximise the total number of connected POIs:

$$
f_{\text{primary}} = \sum_{i} Y_i
$$

where \(Y_i\) indicates whether POI \(i\) is connected (\(Y_i = 1\)) or not (\(Y_i = 0\)). This differs from Scenario 3 only in that each POI contributes a weight of 1, rather than its estimated user count \(u_i\) — so the model maximises the *count* of connected POIs rather than the *population* reached.

### Constraints

In addition to the shared constraints (at most one technology per POI, and the fibre relay dependencies) this scenario applies a mandatory budget constraint: total spending may not exceed the budget specified in the scenario parameters above:

$$
\sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech} \;\cdot\; T \;\leq\; B
$$

where \(\gamma_{i,\,tech}\) is the annual cost of serving POI \(i\) with technology \(tech\) (derived in the cost-function sections above), and \(T\) is the project planning period.

## Scenario 5: Assign technologies by ranking

_This scenario is called **Ranking** in CPP._

### Scenario parameters

| Description | Example value |
|------------|---------------|
| Budget (USD) | _(none by default; optional)_ |
| Technology ranking | fibre > cellular > p2p > satellite |
| Project planning period (years) | 10 |
| Demand per user (Mbps) | 2 |

### Purpose

This scenario takes the perspective of a planner who has already decided which technologies they prefer, and wants the model to respect that preference rather than work it out from costs or revenues. It answers the question: *given my stated order of preference, which technology should each POI receive?*

The typical use is a national strategy that favours connecting POIs with fibre wherever it is feasible, falling back to cellular, then point-to-point, and using satellite only where nothing else will reach. Unlike the preceding scenarios, the outcome is driven by policy preference rather than by financial optimisation.

Preferences are expressed as a **ranking** over the technologies in use, where rank 1 is the most preferred. In CPP, the ranking is set with the _Technology ranking_ parameter, by dragging the technologies into the preferred order. The default order is fibre > cellular > p2p > satellite. Technologies that are not included in the analysis are ignored, and the remaining ones keep their relative order.

### Primary objective

Each technology is converted from its rank into a **preference score**, so that the most preferred technology carries the highest value. For \(M\) technologies in use, where \(R_{tech} \in \{1, \ldots, M\}\) is the rank of a technology:

$$
s_{tech} = M + 1 - R_{tech}
$$

With the default ranking of four technologies this gives fibre \(= 4\), cellular \(= 3\), p2p \(= 2\) and satellite \(= 1\). The objective is then to maximise the total preference score across all assignments:

$$
f_{\text{primary}} = \sum_{i}\sum_{tech} s_{tech} \, X_{i,\,tech}
$$

Note that \(s_{tech}\) depends only on the technology, not on the POI. Costs and revenues do not appear in the objective at all: they enter the scenario only through the budget constraint, when one is set. The practical consequence is that **without a budget the model generally assigns every POI its highest-ranked feasible technology**. A lower-ranked technology may still be chosen when it can meet the POI's throughput requirement and the preferred one cannot, because of the secondary [capacity objective](#objective-function). The optimisation becomes substantive once a budget is introduced, as the model must then decide where to spend on preferred-but-costly technologies and where to accept a lower-ranked alternative.

### Constraints

In addition to the shared constraints (at most one technology per POI, and the fibre relay dependencies) this scenario applies one of the following, depending on the budget setting:

**Without a budget**, every POI must be connected:

$$
\sum_{tech} X_{i,\,tech} = 1 \qquad \forall\, i
$$

**With a budget**, POIs need not all be connected, and total spending may not exceed the budget specified in the [Scenario parameters](#scenario-parameters_4):

$$
\sum_{i}\sum_{tech} \gamma_{i,\,tech}\, X_{i,\,tech} \;\cdot\; T \;\leq\; B
$$

where \(\gamma_{i,\,tech}\) is the annual cost of serving POI \(i\) with technology \(tech\), and \(T\) is the project planning period. Under a budget the model maximises total preference score within the cap.
