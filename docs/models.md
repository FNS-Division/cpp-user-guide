# Analyses

## Demand

The demand analysis estimates the number of people residing within a defined radius of each point of interest (POI) by leveraging granular population datasets. This serves two purposes: approximating the number of active internet users at each POI, and deriving the total throughput (in Mbps) that any technology option must provide to meet that demand.

If the input data includes values for `total_mbps` (total bandwidth demand in Mbps) or `number_of_users` (peak concurrent internet users), those user-supplied values are used directly. Otherwise, both quantities are estimated by the demand analysis as described below.

**Number of users** is estimated as:

$$N_{\text{users}} = P_{\text{radius}} \times r_{\text{user}} \times r_{\text{sim}}$$

where \(P_{\text{radius}}\) is the population within `radius_for_demand` km of the POI, \(r_{\text{user}}\) is the user rate (e.g. the share of the population of school age, for a school connectivity analysis), and \(r_{\text{sim}}\) is the simultaneity rate — the share of those users expected to be online at the same time, so that \(N_{\text{users}}\) represents peak concurrent users rather than the total user base.

_Figure: Population buffers used to estimate the number of users around points of interest._

![demand-estimation](images/CPP-DEMAND.png)

**Total throughput demand** is estimated as:

$$T = \text{clip}\left(d_{\text{user}} \times N_{\text{users}},\ T_{\text{min}},\ T_{\text{max}}\right)$$

where \(d_{\text{user}}\) is the per-user demand in Mbps, and the estimate is constrained between a floor \(T_{\text{min}}\) and a ceiling \(T_{\text{max}}\).

The floor \(T_{\text{min}}\) (20 Mbps) ensures that every POI is assigned a minimum viable level of demand, even where the surrounding population is very sparse or absent. The ceiling \(T_{\text{max}}\) avoids unrealistically high estimates and is defined as the highest throughput achievable across any of the supported technology options:

$$T_{\text{max}} = \max\left(T_{\text{fiber}},\ T_{\text{p2area}},\ T_{\text{p2p}},\ T_{\text{satellite}}\right)$$

_Figure: Predicted throughput as a function of the number of concurrent users. Demand rises linearly with users but is held at a floor (20 Mbps) for sparse locations and capped at a ceiling (\(T_{\text{max}}\))._

![demand-curve](images/demand-curve.png)

### Required data inputs

- Points of interest (POI layer)

Population data is automatically retrieved by the model from [WorldPop](https://hub.worldpop.org/geodata/listing?id=136).

### Analysis parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `radii` | Buffer radii (km) around each POI; all distances are reported in the outputs | [1, 3, 5] | No |
| `radius_for_demand` | The radius (km) used to estimate the number of users, drawn from `radii` | 1 | No |
| `mbps_demand_per_user` | Per-user bandwidth demand (Mbps) | 2 | Yes |
| `user_rate` | Share of the local population counted as users (1 = entire population) | 0.25 | No |
| `simultaneous_users_rate` | Share of users expected to be online at the same time, used to convert the user base into peak concurrent users | 0.10 | No |
| `overlap_allowed` | Whether buffers around POIs may overlap; if `False`, overlapping areas are assigned to a single POI to avoid double-counting | True | No |
| `max_throughput_fiber` | Maximum achievable download speed via fibre (Mbps) | 15,000 | No |
| `max_throughput_p2area` | Maximum achievable download speed via cellular (Mbps) | 900 | No |
| `max_throughput_p2p` | Maximum achievable download speed via point-to-point microwave (Mbps) | 400 | No |
| `max_throughput_sat` | Maximum achievable download speed via satellite (Mbps) | 400 | No |

_Non-configurable parameters are hard-coded to the default values shown above._

## Electrification

The electrification analysis determines whether each point of interest (POI) has access to electricity. If the input data includes a value for `has_electricity`, that user-supplied value is used directly. Otherwise, electrification status is inferred from the global electrification map of Arderne et al. (2020), which predicts the medium-voltage grid from OpenStreetMap and night-time lights data, and from it identifies electrified settlements ("targets") and the likely low-voltage (LV) network at a resolution of approximately 250 m.

The two layers are merged into a single map, and a POI is considered electrified if its location falls on a pixel marked as electrified in either layer. Where the map has no data, the POI is treated as not electrified.

### Required data inputs

- Points of interest (POI layer)

Electrification data is automatically retrieved by the model from [Zenodo](https://zenodo.org/records/3628142).

### Reference

Arderne, C., Zorn, C., Nicolas, C. & Koks, E. E. (2020). Predictive mapping of the global power system using open data. _Scientific Data_, 7, 19. [doi:10.1038/s41597-019-0347-4](https://doi.org/10.1038/s41597-019-0347-4)

# Models

## Fibre

The fibre path model identifies the shortest paths for connecting unconnected points of interest (POIs) to the existing optical fibre network using the road network. By minimizing the total length of fibre required, this model reduces overall deployment costs while efficiently extending connectivity.

To start with, the model connects POIs and fibre nodes to the existing road network using straight lines (unless they are already on the road network). Then, for each unconnected POI, it computes the shortest path to all fibre nodes. POIs that are already connected to the fibre network can also act as fibre nodes, from which the fibre network can be extended.

_Figure: Graph initialization and fibre path algorithm (school connectivity example)_

![graph-initialization](images/graph-initialization.png)

At each step of the algorithm, new connections are made between connected and unconnected points as long as the length of the new connection is below a specified threshold. For example, it can be specified that no single fibre connection should be longer than 5 kilometres.

This approach enables economies of scale: POIs can act as relay points for neighbouring POIs, enabling connectivity without each one needing to connect directly to a transmission node. This approach optimises resource usage and simplifies network expansion.

In practice, this model is an application of Kruskal's algorithm to find a Minimum Spanning Tree (MST) in a network graph, where the edges are the road network and the vertices are POIs and fibre nodes. The MST ensures the minimal fibre path necessary to connect all relevant points while adhering to road network constraints related to distance.

_Figure: Output of fibre path algorithm_

![nam-fibre-lines](images/CPP-FP-MODELS.png)

### Feasibility

Fibre is considered a feasible technology for a POI if the algorithm is able to connect that POI to the fibre network, given the algorithm constraints - particularly the maximum length of fibre allowed per connection. In practice, fibre will not be feasible for POIs that are very far away from transmission nodes or are unreachable by road.

### Required data inputs

- Points of interest
- Transmission nodes

The data on the road network is automatically fetched by the model from OpenStreetMap.

### Model parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `max_connection_distance` | Maximum allowable distance for a single connection (metres) | 50,000 | Yes |
| `network_type` | Type of road network to consider | `all_public` | No |
| `distance_metric` | Metric used to compute distances in the network | `length` | No |
| `n_clusters` | Number of geographical clusters used for analysis (1 = no clustering) | 1 cluster per 10,000 km<sup>2</sup> | No |
| `use_road_data` | Whether to use road network data for distance calculations | `True` | No |

_Non-configurable parameters are hard-coded to the default values shown above._

### Fibre cost function

The fibre cost function depends on the parameters below.

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `hw_setup_cost_fibre` | Hardware setup cost per POI (USD) | 500 | Yes |
| `focl_constr_cost_fibre` | Fibre optic cable construction cost (USD/km) | 20,000 | Yes |
| `reinv_period_fibre` | Hardware reinvestment period (years) | 10 | Yes |
| `an_hw_maint_and_repl_fibre` | Annual hardware maintenance and replacement cost (fraction of initial CAPEX) | 0.05 | Yes |
| `an_isp_fees_one_mbps_fibre` | Annual ISP retail fees (USD/Mbps/year) | 5.5 | Yes |
| `max_throughput_fibre` | Maximum achievable download speed via fibre (Mbps). The throughput is capped at this value. | 15,000 | No |
| `interest_rate` | Discount rate used to compute present values | 0.02 | No |

_Non-configurable parameters are hard-coded to the values shown above._

#### Inputs

In addition to the parameters above, the cost function takes the following quantities, derived upstream for each POI:

- \(L\) — fibre length required to connect the POI (km)
- \(Q\) — throughput (Mbps)
- \(P\) — project period over which costs and revenues are evaluated (years)
- \(e\) — fibre expansion factor, applied to the estimated length to account for routing overhead (default 1.1)

#### Capital expenditure (CAPEX)

Initial CAPEX combines the fixed hardware setup cost with the cost of constructing the required fibre. The fibre length is scaled by the expansion factor \(e\) to reflect that the cable actually laid exceeds the estimated path length:

$$
\text{CAPEX}_{\text{init}} = \mathtt{hw\_setup\_cost\_fibre} + e \cdot L \cdot \mathtt{focl\_constr\_cost\_fibre}
$$

Hardware is replaced at regular intervals over the project period. The number of reinvestments is the number of complete reinvestment cycles elapsed:

$$
\text{CAPEX}_{\text{reinv}} = \mathtt{hw\_setup\_cost\_fibre} \cdot \left\lfloor \frac{P}{\mathtt{reinv\_period\_fibre}} \right\rfloor
$$

Total CAPEX is therefore:

$$
\text{CAPEX}_{\text{total}} = \text{CAPEX}_{\text{init}} + \text{CAPEX}_{\text{reinv}}
$$

#### Operating expenditure (OPEX)

Annual OPEX is a fixed fraction of the initial CAPEX, covering maintenance and replacement:

$$
\text{OPEX}_{\text{annual}} = \mathtt{an\_hw\_maint\_and\_repl\_fibre} \cdot \text{CAPEX}_{\text{init}}
\qquad
\text{OPEX}_{\text{total}} = P \cdot \text{OPEX}_{\text{annual}}
$$

#### Cost of ownership

The total cost of ownership over the project period is the sum of total CAPEX and total OPEX:

$$
\text{CoO} = \text{CAPEX}_{\text{total}} + \text{OPEX}_{\text{total}}
$$

#### Revenue

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `max_throughput_fibre`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{max\_throughput\_fibre}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_fibre}
\qquad
\text{Rev}_{\text{total}} = P \cdot \text{Rev}_{\text{annual}}
$$

#### Profit

Profit over the project period is total revenue less the cost of ownership:

$$
\text{Profit} = \text{Rev}_{\text{total}} - \text{CoO}
$$

#### Annualised cost

For per-year reporting, CAPEX is annualised by spreading total CAPEX evenly across the project period and adding annual OPEX:

$$
\text{Cost}_{\text{annual}} = \frac{\text{CAPEX}_{\text{total}}}{P} + \text{OPEX}_{\text{annual}}
$$

#### Present values

Costs and revenues are discounted to present value using the present value interest factor of an annuity (PVIFA), at interest rate \(i\):

$$
\text{PVIFA} = \frac{1 - (1 + i)^{-P}}{i}
$$

$$
\text{PV}_{\text{costs}} = \text{Cost}_{\text{annual}} \cdot \text{PVIFA}
\qquad
\text{PV}_{\text{revenues}} = \text{Rev}_{\text{annual}} \cdot \text{PVIFA}
$$

The net present value is the difference between the present value of revenues and the present value of costs.

## Cellular

The cellular model relies on cellular coverage analysis. If mobile coverage contours are provided, such as in the Figure below, then the coverage status is determined by overlaying the POIs over this layer.

_Figure: Mobile coverage contours_

![4g-coverage-small](images/CPP-COVERAGE-MODELS.png)

If no mobile coverage contours are provided, then the locations of cell sites have to be provided and mobile coverage is determined by the distance from a cell site. Each site is assumed to provide coverage within a specified maximum radius, which is controlled by the model parameter `coverage_distance`.

### Feasibility

Cellular is considered a feasible technology for a POI if it is within the cellular coverage area (4G or 5G).

### Required data inputs

- Points of interest
- Mobile coverage contours or Cell Sites

### Model parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `coverage_distance` | Distance around cell sites used to approximate coverage when no map is available (metres) | 5,000 | No |
| `coverage_type` | Default network type for coverage buffers when no map is available | `4G` | No |

_Non-configurable parameters are hard-coded to the default values shown above._

### Cellular cost function

The cellular cost function depends on the parameters below.

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `hw_setup_cost_p2area` | Hardware setup cost per POI (USD) | 120 | Yes |
| `an_hw_maint_and_repl_p2area` | Annual hardware maintenance and replacement cost (fraction of initial CAPEX) | 0.12 | Yes |
| `an_isp_fees_one_mbps_p2area` | Annual ISP retail fees (USD/Mbps/year) | 4.5 | Yes |
| `reinv_period_p2area` | Hardware reinvestment period (years) | 5 | Yes |
| `max_throughput_p2area` | Maximum achievable download speed via cellular (Mbps). The throughput is capped at this value. | 900 | No |
| `interest_rate` | Discount rate used to compute present values | 0.02 | No |

_Non-configurable parameters are hard-coded to the default values shown above._

#### Inputs

In addition to the parameters above, the cost function takes the following quantities, derived upstream for each POI:

- \(Q\) — throughput (Mbps)
- \(P\) — project period over which costs and revenues are evaluated (years)

#### Capital expenditure (CAPEX)

Unlike fibre, cellular deployment has no per-distance construction cost; initial CAPEX is simply the hardware setup cost:

$$
\text{CAPEX}_{\text{init}} = \mathtt{hw\_setup\_cost\_p2area}
$$

Hardware is replaced at regular intervals over the project period. The number of reinvestments is the number of complete reinvestment cycles elapsed:

$$
\text{CAPEX}_{\text{reinv}} = \text{CAPEX}_{\text{init}} \cdot \left\lfloor \frac{P}{\mathtt{reinv\_period\_p2area}} \right\rfloor
$$

Total CAPEX is therefore:

$$
\text{CAPEX}_{\text{total}} = \text{CAPEX}_{\text{init}} + \text{CAPEX}_{\text{reinv}}
$$

#### Operating expenditure (OPEX)

Annual OPEX is a fixed fraction of the initial CAPEX, covering maintenance and replacement:

$$
\text{OPEX}_{\text{annual}} = \mathtt{an\_hw\_maint\_and\_repl\_p2area} \cdot \text{CAPEX}_{\text{init}}
\qquad
\text{OPEX}_{\text{total}} = P \cdot \text{OPEX}_{\text{annual}}
$$

#### Cost of ownership

The total cost of ownership over the project period is the sum of total CAPEX and total OPEX:

$$
\text{CoO} = \text{CAPEX}_{\text{total}} + \text{OPEX}_{\text{total}}
$$

#### Revenue

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `max_throughput_p2area`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{max\_throughput\_p2area}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_p2area}
\qquad
\text{Rev}_{\text{total}} = P \cdot \text{Rev}_{\text{annual}}
$$

#### Profit

Profit over the project period is total revenue less the cost of ownership:

$$
\text{Profit} = \text{Rev}_{\text{total}} - \text{CoO}
$$

#### Annualised cost

For per-year reporting, CAPEX is annualised by spreading total CAPEX evenly across the project period and adding annual OPEX:

$$
\text{Cost}_{\text{annual}} = \frac{\text{CAPEX}_{\text{total}}}{P} + \text{OPEX}_{\text{annual}}
$$

#### Present values

Costs and revenues are discounted to present value using the present value interest factor of an annuity (PVIFA), at interest rate \(i\):

$$
\text{PVIFA} = \frac{1 - (1 + i)^{-P}}{i}
$$

$$
\text{PV}_{\text{costs}} = \text{Cost}_{\text{annual}} \cdot \text{PVIFA}
\qquad
\text{PV}_{\text{revenues}} = \text{Rev}_{\text{annual}} \cdot \text{PVIFA}
$$

The net present value is the difference between the present value of revenues and the present value of costs.

## Point-to-Point

The point-to-point model evaluates the feasibility of establishing radio links between points of interest (POIs) and cell sites using visibility analysis. This involves assessing whether the line of sight between a POI and a cell site is obstructed, ensuring that only feasible links are considered for deployment. The analysis uses open topography data from the [Shuttle Radar Topography Mission](https://www.earthdata.nasa.gov/data/instruments/srtm) (SRTM), which provides 30-meter resolution elevation data. The maximum visibility limit is set at 30 kilometres, meaning that cell sites beyond this distance are not considered visible or feasible for point-to-point connectivity.

_Figure: Visible cell site_

![visible-cell-site](images/visible-cell-site.png)

_Figure: Obstructed cell site_

![not-visible-cell-site](images/not-visible-cell-site.png)

### Feasibility

Point-to-point microwave is considered a feasible technology for a POI if at least one cell site (or another POI) is visible from the POI.

### Required data inputs

- Points of interest
- Cell sites

### Model parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `search_radius` | Search radius for nearby cell sites (km) | 30 | No |
| `poi_antenna_height` | Height of the POI antenna (metres) | 75th percentile of the country's building height distribution, from [GlobalBuildingAtlas](https://essd.copernicus.org/articles/17/6647/2025/); 5 metres if not available | No |
| `num_visible` | Number of visible cell sites to consider | 1 | No |
| `allowed_radio_types` | Allowed radio types for cell sites | `['2G','3G','4G','5G']` | No |

_Non-configurable parameters are hard-coded to the default values shown above._

### Point-to-point cost function

The point-to-point cost function depends on the parameters below. Beyond the hardware and bandwidth costs, it carries spectrum licence fees, charged both as a one-time fee and as a recurring annual fee.

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `hw_setup_cost_p2p` | Hardware setup cost, including access links and assuming one hop per POI (USD/POI) | 3,000 | Yes |
| `access_link_bandwidth_p2p` | Bandwidth per access link (MHz) | 40 | Yes |
| `one_time_license_fee_1mhz_p2p` | One-time licence fee (USD/MHz) | 50 | Yes |
| `an_license_fee_1mhz_p2p` | Annual recurring licence fee (USD/MHz/year) | 15 | Yes |
| `an_hw_maint_and_repl_p2p` | Annual hardware maintenance and replacement cost (fraction of hardware CAPEX) | 0.1 | Yes |
| `an_isp_fees_one_mbps_p2p` | Annual ISP retail fees (USD/Mbps/year) | 5.5 | Yes |
| `reinv_period_p2p` | Hardware reinvestment period (years) | 7 | Yes |
| `max_throughput_p2p` | Maximum achievable download speed via point-to-point microwave (Mbps). The throughput is capped at this value. | 400 | No |
| `interest_rate` | Discount rate used to compute present values | 0.02 | No |

_Non-configurable parameters are hard-coded to the default values shown above._

#### Inputs

In addition to the parameters above, the cost function takes the following quantities, derived upstream for each POI:

- \(Q\) — throughput (Mbps)
- \(P\) — project period over which costs and revenues are evaluated (years)

#### Licensed bandwidth

Spectrum licence fees are charged per MHz of licensed bandwidth. With a single access link per POI, this is simply the access link bandwidth:

$$
B = \mathtt{access\_link\_bandwidth\_p2p}
$$

This bandwidth drives both the one-time and recurring licence fees:

$$
F_{\text{licence}}^{\text{once}} = \mathtt{one\_time\_license\_fee\_1mhz\_p2p} \cdot B
\qquad
F_{\text{licence}}^{\text{annual}} = \mathtt{an\_license\_fee\_1mhz\_p2p} \cdot B
$$

#### Capital expenditure (CAPEX)

Hardware CAPEX is the per-POI setup cost, which includes the access link:

$$
\text{CAPEX}_{\text{hw}} = \mathtt{hw\_setup\_cost\_p2p}
$$

Initial CAPEX adds the one-time licence fee to the hardware CAPEX:

$$
\text{CAPEX}_{\text{init}} = \text{CAPEX}_{\text{hw}} + F_{\text{licence}}^{\text{once}}
$$

Hardware is replaced at regular intervals over the project period. Reinvestment applies only to the hardware component — the one-time licence fee is not repaid:

$$
\text{CAPEX}_{\text{reinv}} = \text{CAPEX}_{\text{hw}} \cdot \left\lfloor \frac{P}{\mathtt{reinv\_period\_p2p}} \right\rfloor
$$

Total CAPEX is therefore:

$$
\text{CAPEX}_{\text{total}} = \text{CAPEX}_{\text{init}} + \text{CAPEX}_{\text{reinv}}
$$

#### Operating expenditure (OPEX)

Annual OPEX combines the recurring licence fee with hardware maintenance and replacement. Maintenance is charged as a fraction of *hardware* CAPEX only, excluding the one-time licence fee:

$$
\text{OPEX}_{\text{annual}} = F_{\text{licence}}^{\text{annual}} + \mathtt{an\_hw\_maint\_and\_repl\_p2p} \cdot \text{CAPEX}_{\text{hw}}
\qquad
\text{OPEX}_{\text{total}} = P \cdot \text{OPEX}_{\text{annual}}
$$

#### Cost of ownership

The total cost of ownership over the project period is the sum of total CAPEX and total OPEX:

$$
\text{CoO} = \text{CAPEX}_{\text{total}} + \text{OPEX}_{\text{total}}
$$

#### Revenue

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `max_throughput_p2p`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{max\_throughput\_p2p}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_p2p}
\qquad
\text{Rev}_{\text{total}} = P \cdot \text{Rev}_{\text{annual}}
$$

#### Profit

Profit over the project period is total revenue less the cost of ownership:

$$
\text{Profit} = \text{Rev}_{\text{total}} - \text{CoO}
$$

#### Annualised cost

For per-year reporting, CAPEX is annualised by spreading total CAPEX evenly across the project period and adding annual OPEX:

$$
\text{Cost}_{\text{annual}} = \frac{\text{CAPEX}_{\text{total}}}{P} + \text{OPEX}_{\text{annual}}
$$

#### Present values

Costs and revenues are discounted to present value using the present value interest factor of an annuity (PVIFA), at interest rate \(i\):

$$
\text{PVIFA} = \frac{1 - (1 + i)^{-P}}{i}
$$

$$
\text{PV}_{\text{costs}} = \text{Cost}_{\text{annual}} \cdot \text{PVIFA}
\qquad
\text{PV}_{\text{revenues}} = \text{Rev}_{\text{annual}} \cdot \text{PVIFA}
$$

The net present value is the difference between the present value of revenues and the present value of costs.

## Satellite

There is no specific model used to assess the feasibility of satellite connections. They are considered always feasible if the satellite model is added to a project, which assumes that there is a satellite connectivity provider in the country.

### Feasibility

Satellite connections are always considered feasible.

### Required data inputs

- Points of interest

### Satellite cost function

The satellite cost function is summarised below.

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `hw_setup_cost_sat` | Hardware setup cost per POI (USD) | 800 | Yes |
| `an_hw_maint_and_repl_sat` | Annual hardware maintenance and replacement cost (fraction of hardware CAPEX) | 0.1 | Yes |
| `an_isp_fees_one_mbps_sat` | Annual ISP retail fees (USD/Mbps/year) | 6.4 | Yes |
| `reinv_period_sat` | Hardware reinvestment period (years) | 5 | Yes |
| `max_throughput_sat` | Maximum achievable download speed via satellite (Mbps). The throughput is capped at this value. | 400 | No |
| `interest_rate` | Discount rate used to compute present values | 0.02 | No |

_Non-configurable parameters are hard-coded to the default values shown above._

#### Inputs

In addition to the parameters above, the cost function takes the following quantities, derived upstream for each POI:

- \(Q\) — throughput (Mbps)
- \(P\) — project period over which costs and revenues are evaluated (years)

#### Capital expenditure (CAPEX)

Satellite deployment has no per-distance or infrastructure construction cost; initial CAPEX is simply the hardware setup cost:

$$
\text{CAPEX}_{\text{init}} = \mathtt{hw\_setup\_cost\_sat}
$$

Hardware is replaced at regular intervals over the project period. The number of reinvestments is the number of complete reinvestment cycles elapsed:

$$
\text{CAPEX}_{\text{reinv}} = \text{CAPEX}_{\text{init}} \cdot \left\lfloor \frac{P}{\mathtt{reinv\_period\_sat}} \right\rfloor
$$

Total CAPEX is therefore:

$$
\text{CAPEX}_{\text{total}} = \text{CAPEX}_{\text{init}} + \text{CAPEX}_{\text{reinv}}
$$

#### Operating expenditure (OPEX)

Annual OPEX is a fixed fraction of the initial CAPEX, covering maintenance and replacement:

$$
\text{OPEX}_{\text{annual}} = \mathtt{an\_hw\_maint\_and\_repl\_sat} \cdot \text{CAPEX}_{\text{init}}
\qquad
\text{OPEX}_{\text{total}} = P \cdot \text{OPEX}_{\text{annual}}
$$

#### Cost of ownership

The total cost of ownership over the project period is the sum of total CAPEX and total OPEX:

$$
\text{CoO} = \text{CAPEX}_{\text{total}} + \text{OPEX}_{\text{total}}
$$

#### Revenue

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `max_throughput_sat`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{max\_throughput\_sat}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_sat}
\qquad
\text{Rev}_{\text{total}} = P \cdot \text{Rev}_{\text{annual}}
$$

#### Profit

Profit over the project period is total revenue less the cost of ownership:

$$
\text{Profit} = \text{Rev}_{\text{total}} - \text{CoO}
$$

#### Annualised cost

For per-year reporting, CAPEX is annualised by spreading total CAPEX evenly across the project period and adding annual OPEX:

$$
\text{Cost}_{\text{annual}} = \frac{\text{CAPEX}_{\text{total}}}{P} + \text{OPEX}_{\text{annual}}
$$

#### Present values

Costs and revenues are discounted to present value using the present value interest factor of an annuity (PVIFA), at interest rate \(i\):

$$
\text{PVIFA} = \frac{1 - (1 + i)^{-P}}{i}
$$

$$
\text{PV}_{\text{costs}} = \text{Cost}_{\text{annual}} \cdot \text{PVIFA}
\qquad
\text{PV}_{\text{revenues}} = \text{Rev}_{\text{annual}} \cdot \text{PVIFA}
$$

The net present value is the difference between the present value of revenues and the present value of costs.