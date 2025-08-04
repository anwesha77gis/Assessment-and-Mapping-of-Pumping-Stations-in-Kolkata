 Problem Statement

Title: Assessment and Mapping of Pumping Stations in Kolkata for Urban Flood Management

Context:
Kolkata, being a low-lying city located along the Hooghly River, is highly vulnerable to waterlogging and urban flooding, especially during the monsoon season. The city depends heavily on an interconnected network of drainage canals and pumping stations to manage stormwater. However, the spatial distribution and performance of these pumping stations vary, and during high rainfall events, certain areas still experience excessive waterlogging due to inefficient coverage or poorly maintained infrastructure.

Problem:
There is a lack of updated, geo-referenced data visualization of the spatial distribution of pumping stations across Kolkata. Urban planners, environmental engineers, and civic authorities require a clear spatial analysis to identify underserved regions and prioritize infrastructure upgrades.


 Solution Statement

This project proposes to:

Digitize and georeference the locations of all major pumping stations in Kolkata.

Map associated drainage canals and water bodies.

Analyze the spatial pattern of coverage in relation to flood-prone zones.

Create a thematic GIS map showcasing the functional layout of the drainage and pumping system in Kolkata.

Use QGIS to provide an open-source visual decision-support tool for authorities and researchers.


The final output will be a GIS project hosted on GitHub that can be used for further analysis and integrated with rainfall and flood data.
Kolkata Pumping Stations GIS Mapping

This repository contains a GIS project focusing on the spatial mapping of pumping stations in Kolkata, India, aimed at improving urban flood management through better infrastructure planning.

  Objective

To create a comprehensive spatial representation of all key pumping stations in Kolkata, along with associated drainage canals and critical infrastructure, using QGIS.

 Features

- Georeferenced map of 27 major pumping stations in Kolkata.
- Overlay of major drainage canals such as Bagjola, Kestopur, and Tollygunge Panchanna Gram.
- Integration of base maps showing roads, rivers (Hooghly), and water bodies.
- Potential to overlay flood-prone zones and rainfall data in future updates.

Project Structure
Kolkata_Pumping_Stations/ │ ├── data/ │   ├── pumping_stations.shp │   ├── drainage_canals.shp │   └── kolkata_basemap.tif │ ├── maps/ │   └── pumping_station_map_output.png │ ├── QGIS_project/ │   └── kolkata_pumping_stations.qgz │ └── README.md
Tools Used

- QGIS 3.x
- GeoTIFF and shapefiles
- Manual digitization from available planning maps
- Vector data layers for canals, stations, and urban layout

 Data Sources

- Manually digitized using base planning maps of Kolkata
- Public domain satellite imagery and OpenStreetMap for basemap support

 Applications

- Urban flood risk analysis
- Drainage infrastructure planning
- Civic infrastructure management by KMC and urban planners

Contribution

Feel free to fork and enhance the project by:

- Adding real-time rainfall data layers
- Integrating IoT sensor or pump efficiency datasets
- Mapping flood occurrence zones historically



Author: Anwesha Das  
Date: August 2025
