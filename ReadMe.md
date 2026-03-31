# WEM Transmission Headroom Analysis & Dataset

This repository hosts a public release of the Wholesale Electricity Market (WEM) Transmission Headroom dataset, alongside visual and written analyses of upcoming grid constraints.

## Repository Contents

* **`transmission_headroom.gpkg`**: A finalized SQLite GeoPackage containing the raw spatial datasets. It includes transmission node identifiers (TNIs), grid proxy capacities, generation and storage pipeline facilities (Under Construction, Proposed), and long-term planned network upgrades.
* **`transmission_headroom_analysis.md`**: A detailed analytical report examining how network limit margins erode across three distinct progressive states: **In Operation (Op)**, **Under Construction (Con)**, and **Proposed (Pro)**.
* **`headroom_comparison_map.png`**: A side-by-side geospatial mapping of the transmission grid, illustrating the drastic shift between currently operational grid parameters and constraints expected due to incoming "under construction" facilities. 

## Context

The Western Australia transmission network is undergoing a significant transformation due to the influx of new generation and especially battery energy storage systems. This sudden increase in intended generation capacity is creating profound 'pinch points' at various corridors across the grid.

In this dataset, we capture this tightening capability by mapping the theoretical "headroom" available at various grid connection terminals. 

By observing the changes between the scenarios, viewers can identify which specific grid terminals remain robust enough to handle new hypothetical clean energy investments without requiring immediate deep transmission upgrades.

## Usage

* The GeoPackage (`.gpkg`) can be opened natively in any standard GIS software (such as QGIS or ArcGIS), or queried directly using Python (`geopandas`) or any SQLite-capable engine.
* The analysis is provided in standard Markdown format.

*Note: The analytical scripts and proprietary data generation methods used to construct this GeoPackage are kept private by the authors.*
