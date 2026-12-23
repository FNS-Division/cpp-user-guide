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

$$T = \max\left(d_{\text{user}} \times N_{\text{users}},\ T_{\text{min}}\right)$$

where \(d_{\text{user}}\) is the per-user demand in Mbps, and \(T_{\text{min}}\) is a floor.

The floor \(T_{\text{min}}\) (10 Mbps) ensures that every POI is assigned a minimum viable level of demand, even where the surrounding population is very sparse or absent. No ceiling is applied: \(T\) is the throughput the POI requires. Each technology's maximum throughput is applied later, in the cost models, which cap the throughput used for costs and revenue and record whether the assigned technology meets the POI's demand.

_Figure: Predicted throughput as a function of the number of concurrent users. Demand rises linearly with users but is held at a floor (10 Mbps) for sparse locations._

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

In the parameter tables below, parameters marked **Yes (advanced)** are only shown in CPP when **Advanced parameters** is switched on in your account settings. When it is switched off, they keep their default values.

## Fibre

The fibre path model identifies the shortest paths for connecting unconnected points of interest (POIs) to the existing optical fibre network using the road network. By minimizing the total length of fibre required, this model reduces overall deployment costs while efficiently extending connectivity.

To start with, the model connects POIs and fibre nodes to the existing road network using straight lines (unless they are already on the road network). Then, for each unconnected POI, it computes the shortest path to all fibre nodes. POIs that are already connected to the fibre network can also act as fibre nodes, from which the fibre network can be extended.

_Figure: Graph initialization and fibre path algorithm (school connectivity example)_

![graph-initialization](images/graph-initialization.png)

At each step of the algorithm, new connections are made between connected and unconnected points as long as the length of the new connection is below a specified threshold. For example, it can be specified that no single fibre connection should be longer than 5 kilometres. A second threshold limits the total fibre length, accumulated over consecutive connections, between a POI and the fibre node that serves it.

This approach enables economies of scale: POIs can act as relay points for neighbouring POIs, enabling connectivity without each one needing to connect directly to a transmission node. This approach optimises resource usage and simplifies network expansion.

In practice, this model is an application of Kruskal's algorithm to find a Minimum Spanning Tree (MST) in a network graph, where the edges are the road network and the vertices are POIs and fibre nodes. The MST ensures the minimal fibre path necessary to connect all relevant points while adhering to road network constraints related to distance.

_Figure: Output of fibre path algorithm_

![nam-fibre-lines](images/CPP-FP-MODELS.png)

### Feasibility

Fibre is considered a feasible technology for a POI if the algorithm is able to connect that POI to the fibre network, given the algorithm constraints - particularly the maximum length of fibre allowed per connection and in total from the fibre node. In practice, fibre will not be feasible for POIs that are very far away from transmission nodes or are unreachable by road.

### Required data inputs

- Points of interest
- Transmission nodes

The data on the road network is automatically fetched by the model from OpenStreetMap.

### Model parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `max_connection_distance` | Maximum allowable distance for a single connection (metres) | 50,000 | Yes |
| `max_passive_extension` | Maximum total fibre length, accumulated over consecutive connections, between a POI and the fibre node that serves it (metres) | 50,000 | Yes (advanced) |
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
| `fiber_max_mbps` | Maximum achievable download speed via fibre (Mbps). The throughput is capped at this value. | 15,000 | Yes |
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

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `fiber_max_mbps`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{fiber\_max\_mbps}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_fibre}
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

The cellular model relies on cellular coverage analysis. The way coverage is assessed is controlled by the model parameter `coverage_method`, which offers three options:

- **Coverage map** (default): the coverage status is determined by overlaying the POIs over mobile coverage contours, such as in the Figure below.
- **Buffers around cell sites**: each cell site is assumed to provide coverage within a fixed radius, `coverage_distance`.
- **Coverage model**: a downlink and uplink link budget is computed between each POI and the surrounding cell sites, with path loss predicted using Recommendation [ITU-R P.1812](https://www.itu.int/rec/R-REC-P.1812). A POI is covered if at least one cell site sector satisfies both links.

_Figure: Mobile coverage contours_

![4g-coverage-small](images/CPP-COVERAGE-MODELS.png)

If the coverage map method is selected but no coverage map is available for the country, the analysis falls back to buffers around cell sites.

### Feasibility

Cellular is considered a feasible technology for a POI if it is within the cellular coverage area (4G or 5G).

### Required data inputs

- Points of interest
- Mobile coverage contours (coverage map method) or Cell sites (buffers and coverage model methods)

### Model parameters

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `coverage_method` | How mobile coverage is assessed: `coverage_map` (coverage map), `buffers` (buffers around cell sites) or `p1812` (coverage model) | `coverage_map` | Yes |
| `run_coverage` | Whether to calculate coverage (`True`) or use the mobile coverage columns of the POI dataset, e.g. `4g_mobile_coverage` (`False`). Coverage is calculated anyway if the dataset has no such columns | `True` | Yes (advanced) |
| `coverage_distance` | Distance around cell sites used to approximate coverage when no map is available (metres) | 5,000 | No |
| `coverage_type` | Default network type for coverage buffers when no map is available | `4G` | No |

_Non-configurable parameters are hard-coded to the default values shown above._

The parameters below only apply, and are only shown in CPP, when `coverage_method` is set to `p1812` (coverage model).

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `p1812_radius_km` | Search radius for serving cell site sectors around each POI (km) | 10 | Yes |
| `p1812_terminal_height_m` | Antenna height of the terminal above ground at the POI (metres) | 1.5 | Yes |
| `p1812_terrain` | Terrain data used: `srtm` (path profiles and ground heights from SRTM 30 m elevation data) or `flat` (terrain is ignored; faster, but optimistic in hilly areas) | `srtm` | Yes |
| `p1812_population_azimuths` | Whether cell sites without azimuth data get three sectors pointed towards the surrounding population, instead of the default 0/120/240 degrees | `False` | Yes |
| `p1812_population_radius_km` | Radius around each cell site in which the population is counted to orient the sectors, when `p1812_population_azimuths` is `True` (km) | 5 | Yes (advanced) |
| `p1812_terminal_tx_power_dbm` | Transmit power of the terminal, for the uplink (dBm) | 23 | Yes (advanced) |
| `p1812_terminal_rx_sensitivity_dbm` | Receiver sensitivity of the terminal, for the downlink (dBm) | -100 | Yes (advanced) |
| `p1812_tower_rx_sensitivity_dbm` | Receiver sensitivity of the cell site, for the uplink (dBm) | -110 | Yes (advanced) |
| `p1812_misc_losses_db` | Miscellaneous losses applied to both links (dB) | 2 | Yes (advanced) |
| `p1812_time_percent` | Percentage of time for which the predicted path loss is not exceeded (1–50%) | 50 | Yes (advanced) |
| `p1812_location_percent` | Percentage of locations for which the predicted path loss is not exceeded (1–99%) | 95 | Yes (advanced) |
| `p1812_coverage_map` | Whether to also compute an area coverage map around the cell sites (see [Area coverage map](#area-coverage-map)) | `False` | Yes |
| `p1812_map_resolution_m` | Cell size of the area coverage map, when `p1812_coverage_map` is `True` (100–5,000 metres). Increased automatically for large areas | 500 | Yes (advanced) |

### Area coverage map

By default, the coverage model only assesses coverage at the POIs. When `p1812_coverage_map` (_Area coverage map_ in CPP) is set to `True`, it also predicts coverage over the whole area around the cell sites, using the same link budget and settings. This output is separate from the _Coverage map_ option of `coverage_method`, which relies on existing mobile coverage contours.

The area is divided into a regular grid, covering all cell sites plus the search radius `p1812_radius_km` on every side. Each grid cell is evaluated at its centre, as if a terminal were located there. One map is produced for each mobile generation (2G, 3G, 4G, 5G) present in the cell sites dataset; cell sites with an unknown radio type are left out. In the project's map view, each map can be coloured by:

- **Margin**: the best link margin (dB) from any sector in range, taking the worse of downlink and uplink. A grid cell is covered if the margin is at least 0 dB.
- **RSRP**: the strongest downlink power (dBm) received from any sector in range.

Locations with no cell site sector within the search radius are left blank.

The grid is limited to 200,000 cells per map. If the chosen resolution would exceed this, larger grid cells are used instead. A finer resolution increases the running time of the analysis.

The area coverage map is for information only: it does not affect the feasibility of cellular or the technology assigned to each POI. The maps can be downloaded as GeoTIFF files (see [Model Outputs](outputs.md#area-coverage-map-results)).

### Cellular cost function

The cellular cost function depends on the parameters below.

| Parameter | Description | Default | Configurable in CPP |
|---|---|---|---|
| `hw_setup_cost_p2area` | Hardware setup cost per POI (USD) | 120 | Yes |
| `an_hw_maint_and_repl_p2area` | Annual hardware maintenance and replacement cost (fraction of initial CAPEX) | 0.12 | Yes |
| `an_isp_fees_one_mbps_p2area` | Annual ISP retail fees (USD/Mbps/year) | 4.5 | Yes |
| `reinv_period_p2area` | Hardware reinvestment period (years) | 5 | Yes |
| `p2area_max_mbps` | Maximum achievable download speed via cellular (Mbps). The throughput is capped at this value. | 900 | Yes |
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

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `p2area_max_mbps`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{p2area\_max\_mbps}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_p2area}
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

The point-to-point model evaluates the feasibility of establishing radio links between points of interest (POIs) and cell sites using visibility analysis. This involves assessing whether the line of sight between a POI and a cell site is obstructed, ensuring that only feasible links are considered for deployment. The analysis uses open topography data from the [Shuttle Radar Topography Mission](https://www.earthdata.nasa.gov/data/instruments/srtm) (SRTM), which provides 30-meter resolution elevation data. The maximum visibility limit is set by the `search_radius` parameter (35 kilometres by default), meaning that cell sites beyond this distance are not considered visible or feasible for point-to-point connectivity. Optionally, the analysis can also require a minimum clearance of the first Fresnel zone, the area around the line of sight that should be kept free of obstacles.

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
| `search_radius` | Search radius for nearby cell sites (km, maximum 35) | 35 | Yes (advanced) |
| `poi_antenna_height_p2p` | Height of the POI antenna (metres). A value of 0 uses the country default | 0, i.e. the 75th percentile of the country's building height distribution, from [GlobalBuildingAtlas](https://essd.copernicus.org/articles/17/6647/2025/); 5 metres if not available | Yes (advanced) |
| `fresnel_enabled_p2p` | Whether a visible link must also meet the first Fresnel zone clearance. If `False`, only the line of sight is assessed (faster) | `False` | Yes (advanced) |
| `frequency_ghz_p2p` | Link frequency used to size the first Fresnel zone, when `fresnel_enabled_p2p` is `True` (GHz) | 5.8 | Yes (advanced) |
| `fresnel_clearance_pct_p2p` | Minimum clearance of the first Fresnel zone for a cell site to count as visible, when `fresnel_enabled_p2p` is `True` (% of the zone's radius; 0 = line of sight only) | 60 | Yes (advanced) |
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
| `p2p_max_mbps` | Maximum achievable download speed via point-to-point microwave (Mbps). The throughput is capped at this value. | 400 | Yes |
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

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `p2p_max_mbps`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{p2p\_max\_mbps}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_p2p}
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
| `satellite_max_mbps` | Maximum achievable download speed via satellite (Mbps). The throughput is capped at this value. | 400 | Yes |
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

Annual revenue is the retail fee paid to the operator, which scales with throughput. Throughput is capped at `satellite_max_mbps`, since operators can only deliver download speeds up to a certain limit:

$$
\text{Rev}_{\text{annual}} = \min\!\left(Q,\ \mathtt{satellite\_max\_mbps}\right) \cdot \mathtt{an\_isp\_fees\_one\_mbps\_sat}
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