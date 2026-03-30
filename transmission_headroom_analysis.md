# Transmission Headroom Database Analysis

Based on an analysis of the transmission dataset within `transmission_headroom.gpkg`, there is a clear and significant tightening of network capacity when moving progressively from the **'Op' (Operational)** scenario through to the **'Con' (Under Construction)** and the speculative **'Pro' (Proposed)** scenarios.

The 'Con' scenario incorporates fully committed generation and storage projects, which drastically claim network capacity. This effect is massively amplified in the 'Pro' scenario, where speculative proposed mega-projects effectively exhaust all remaining theoretical grid capacity.

## 1. Network Constraint Changes (Op vs. Con)

*[Please insert the generated image 'headroom_comparison_map.png' here manually in Google Docs]*

The constraints become noticeably more restrictive:
* **Fewer "Open" Nodes:** In the 'Op' scenario, **66** Transmission Node Identifiers (TNIs) have positive capacity. In the 'Con' scenario, this number nearly halves to just **38** TNIs.
* **More "Congested" Nodes:** The number of TNIs flagged with "negative" headroom (meaning they are already congested or would breach constraints) jumps from **98** in 'Op' to **126** in 'Con'.
* **Widespread Headroom Erosion:** The average available proxy headroom across the grid drops sharply from approximately **1,467 MW** (Op) to just **182.7 MW** (Con). In the 'Pro' scenario, this collapses entirely to an average of **-2,760 MW**.
* **Major Binding Constraints:** Some nodes experience massive capacity drops because new build projects trigger overarching corridor limits. For example, TNIs like Munday (WMDY), South Fremantle (WSFT), and Riverton (WRTN) lose over **4,035 MW** of headroom (dropping from ~6275 MW to 2240 MW). This is heavily driven by the binding constraint: `RCM-RCC2025-CY2027-S4>{NT-SPK 81}[NT81-NEB (NT~)]`.

## 2. TNIs with Capacity for Additional Generation/Batteries

Despite the tightened conditions, there are still **38 TNI nodes** that successfully maintain "positive" capacity in the 'Con' scenario, making them viable candidates to host an additional electrical generator or battery system without immediate transmission upgrades.

The highest available capacity at these resilient nodes is now capped at just **232.7 MW** (down from about 651.9 MW to 1,467 MW in the 'Op' scenario). 

According to the data, the topmost capable nodes under the tighter 'Con' constraints all share this ~232.7 MW limit. A sample of these prime TNIs include:
* **Arkana** (WARK)
* **Yanchep** (WYCP)
* **Mullaloo** (WMUL)
* **North Beach** (WNBH)
* **Neerabup Terminal** (WNBT)
* **Nowergup** (WNOW)
* **North Perth** (WNPH)
* **Northern Terminal** (WNTT)
* **Osborne Park** (WOPK)
* **Whiteman Park** (WWHT)

*(Note: In the 'Pro' scenario, mathematically **0 TNIs** maintain positive capacity, meaning all nodes are fully congested under the full proposed capacity pipeline)*.

## 3. Impact of 'Under Construction' and 'Proposed' Facilities

The transition from 'Op' to 'Con' wipes out headroom significantly because the grid is absorbing an unprecedented influx of new generation and storage. There are 8 new facilities slated as "Under Construction", representing **1,900 MW** in raw nameplate capacity. After applying technical conversion multipliers (`rlm_factor` adjustments based on the technology types), this amounts to **1,420 MW of "effective" capacity** fighting for space.

### The Southern Storage Wall (Collie)
**Total Effective Impact:** ~1,151 MW 
By far the most drastic impact comes from an intense concentration of utility-scale batteries slated for the South-West grid:
* **Collie Battery Energy Storage System (CBESS):** 500 MW 
* **Collie BESS Stage 2:** 300 MW 
* **Synergy Collie BESS Stage 1:** 176 MW 
* **Synergy Collie BESS Stage 2:** 175 MW 

All four of these major Storage facilities act with a powerful 1.00 (`rlm_factor`) meaning they effectively represent over 1.1 Gigawatts of full-capacity generation capability coming online in the Southern corridor. Because batteries discharge at full rating locally around the Collie area, they will immediately displace and saturate the southern lines up towards the metropolitan load centers.

### The Northern Corridor Pinch 
**Total Effective Impact:** ~132 MW 
* **Parron Wind Farm:** 490 MW Nameplate (but scaled to roughly 122.5 MW effective due to a 0.25 `rlm_factor` for Wind). Mapped to proxy with Emu Downs.
* **Iluka Resources Renewable Energy Project:** 9.4 MW mapped near Yandin.

The introduction of the massive Parron Wind Farm directly stresses the northern lines (e.g., tying closely to the Neerabup Terminal / Emu Downs corridor). This 132 MW of additional effective load passing downwards is exactly what pushes the `NT81-NEB` (Neerabup–Three Springs) line into acting as a binding constraint, which drastically drops the headroom available at subsequent metro nodes like Munday and South Fremantle.

### The Eastern Outskirts (Merredin)
**Total Effective Impact:** ~137.5 MW 
* **Merredin BESS:** 100 MW (Storage)
* **King Rocks Wind Farm:** 150 MW Nameplate, approx 37.5 MW effective. Mapped to Merredin Solar.

These additions inject power roughly halfway to Kalgoorlie, which generally restricts headroom on the Eastern transmission paths heading back towards the coastal loads.

## 4. The Tsunami of 'Proposed' Facilities (Pro Scenario)

**Total Effective Impact:** ~52,782 MW 
The 'Pro' scenario introduces 19 new speculative facilities that completely saturate the theoretical capacity. Key contributors include massive multi-gigawatt long-term mega-projects such as the **Western Green Energy Hub** and the **Bellwether Wind Farm**, along with large-scale storage projects like the **Kemerton BESS** and **Merredin Big Battery**. 

This uncoordinated influx of proposed generation highlights that the current grid cannot mathematically support all prospective pipelines without monumental infrastructure scaling across all corridors.

## 5. Planned Upgrades Targeting the Northern Corridor Bottleneck

While the `RCM-RCC2025-CY2027-S4>{NT-SPK 81}[NT81-NEB (NT~)]` binding constraint and its associated `NT81-NEB` line element act as a major bottleneck in the modeled 'Con' scenario, there are concrete plans to relieve it. According to the `planned_upgrades` table, two distinct projects target this specific constraint:

1. **CEL-North (Expected 2027):** A near-term line upgrade project intended to reinforce the existing Neerabup–Three Springs transmission lines. This upgrade will inject approximately **1,000 MW** of added capacity into the NT81-NEB element.
2. **CEL-Chittering (Expected 2033):** A long-term structural reinforcement project establishing a new T9 terminal northeast of Perth and expanding the Neerabup Terminal, adding approximately **1,600 MW** of capacity.

Because this bottleneck is actively targeted by the 2027 **CEL-North** upgrade, the sharp constraint limitations currently observed at affected nodes (like Munday and South Fremantle) should be significantly alleviated in the medium-term once the added line capacity becomes operational.

For a developer looking to site a new battery or generator, focusing feasibility studies around these specific Northern and Metro connection points would be the safest bet to avoid deep network constraint issues.

## 6. Key Caveats and Unmodelled Factors

While this capacity mapping provides a clear snapshot of generation constraints, it is important to recognize key caveats inherent in the modeling:

* **Unmodelled Load Additions:** This analysis primarily tracks the network's ability to host new *generation* and *storage discharging*. It does not fully model the dynamic impact of major new energy consumers (e.g., large industrial loads, mining expansions, or data centers) entering the system.
* **Load as a Constraint Reliever:** Because load draws power from the system, adding a large consumer adjacent to a severely congested generation corridor (such as siting a data center near the Collie BESS concentration or the Northern wind farms) acts as a local power "sink." This can essentially absorb the surplus power locally, alleviating downstream line constraints and actively *increasing* the generation headroom in that area.
* **Load as a Constraint Exacerbator:** Conversely, if new large loads connect far downstream of the transmission bottlenecks (e.g., pulling heavily from within the Metro area while new generation remains stuck behind the `NT81-NEB` constraint), it forces more power through the already congested lines, worsening the bottleneck constraint.
* **Dynamic Operation Profiles of Batteries:** Battery Storage systems (like those slated for Collie and Merredin) are bidirectional. While this analysis treats them conservatively as full-capacity dispatchers (1.00 `rlm_factor`), their *charging* behavior during off-peak, high-solar periods actually serves as a transmission-alleviating load. A chronological dispatch model is required to understand their hour-to-hour real-world impact.
