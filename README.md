![Open Geospatial Solutions banner](assets/opengeos_banner.png)

# Open Geospatial Solutions

## 📖 Introduction

**Open Geospatial Solutions (opengeos)** builds free, open-source tools that make geospatial data easier to find, analyze, and visualize, from a Jupyter notebook to the web browser, the desktop, and AI agents. The [opengeos](https://github.com/opengeos) GitHub organization hosts GIS platforms, Python and Rust libraries, AI tools, open data catalogs, and plugins for QGIS and MapLibre. The projects are developed and maintained by a community of geospatial developers and researchers, and most are released under the MIT license. If you are interested in hosting an open-source project with us, please submit a request on the [Discussion Board](https://github.com/opengeos/opengeos.github.io/discussions). We always welcome new contributors and collaborators.

Join our [Discord server](https://discord.gg/UgZecTUq5P) or [Zulip chat](https://opengeos.zulipchat.com) 👇

[![Discord](https://dcbadge.limes.pink/api/server/https://discord.gg/UgZecTUq5P)](https://discord.gg/UgZecTUq5P)

## 🔐 OAuth Application

Open Geospatial Solutions is the public home page for the Open Geospatial Solutions OAuth application. The app is used by OpenGeoS geospatial tools, notebooks, plugins, and web applications to let users sign in with Google and, only after user consent, connect to the Google services needed for geospatial workflows such as mapping, data access, catalog exploration, and analysis.

The app requests only the Google permissions required by the specific OpenGeoS tool a user chooses to run. User data is used to provide the requested geospatial workflow and is handled according to the [Privacy Policy](https://opengeos.org/privacy/) and [Terms of Service](https://opengeos.org/terms/).

## ⭐ Flagship Projects

- [GeoLibre](https://geolibre.app) A lightweight, cloud-native GIS that runs in the browser, on the desktop, on mobile, and inside Jupyter
- [RustGIS](https://rustgis.app) A fast, free and open-source desktop GIS in pure Rust
- [leafmap](https://leafmap.org) Interactive mapping and geospatial analysis with minimal coding in Jupyter
- [geemap](https://geemap.org) Interactive analysis and visualization with Google Earth Engine
- [segment-geospatial](https://samgeo.gishub.org) Segmenting geospatial data with the Segment Anything Model (SAM)
- [geoai](https://opengeoai.org) Artificial intelligence for geospatial data
- [GeoAgent](https://geoagent.gishub.org) A multimodal AI agent for geospatial analysis and visualization
- [terrio](https://terrio.dev) Pure-Rust geospatial raster and vector data I/O, with no GDAL dependency

## 🗺️ GIS Platforms

- [GeoLibre](https://github.com/opengeos/GeoLibre) Cloud-native GIS for the browser, desktop, mobile, and Jupyter
- [GeoLibre Plugins](https://github.com/opengeos/geolibre-plugins) The GeoLibre plugin marketplace
- [geolibre-r](https://github.com/opengeos/geolibre-r) GeoLibre for R, Quarto, R Markdown, and Shiny
- [GeoLibre Plugin Template](https://github.com/opengeos/geolibre-plugin-template) A starter template for GeoLibre plugins
- [RustGIS](https://github.com/opengeos/RustGIS) A fast desktop GIS in pure Rust
- [RustGIS Plugins](https://github.com/opengeos/rustgis-plugins) The RustGIS plugin SDK, samples, and registry
- [RustGIS Plugin Template (Rust)](https://github.com/opengeos/rustgis-plugin-template) Build RustGIS plugins in Rust and WebAssembly
- [RustGIS Plugin Template (Python)](https://github.com/opengeos/rustgis-python-plugin-template) Build RustGIS plugins in Python

## 🦀 Rust

A growing stack of pure-Rust geospatial tools: no GDAL, PROJ, or other native libraries required.

- [RustGIS](https://github.com/opengeos/RustGIS) A fast, free and open-source desktop GIS
- [rustgis-official-plugins](https://github.com/opengeos/rustgis-official-plugins) Basemaps, historical imagery, vector tools and more, as sandboxed WebAssembly modules
- [rustgis-nasa-opera](https://github.com/opengeos/rustgis-nasa-opera) NASA OPERA surface water, disturbance, and SAR products in RustGIS
- [terrio](https://github.com/opengeos/terrio) Raster and vector data I/O
- [lidar-rs](https://github.com/opengeos/lidar-rs) Nested depression delineation, LiDAR gridding, and fill-and-spill inundation simulation
- [richdem-rs](https://github.com/opengeos/richdem-rs) DEM hydrologic and terrain analysis (a Rust port of RichDEM)
- [opera-rs](https://github.com/opengeos/opera-rs) Search, visualize, and analyze NASA OPERA data (CLI, MCP, Rust, Python)
- [cuadrs](https://github.com/opengeos/cuadrs) Labeled N-dimensional arrays and multi-dimensional datasets
- [whitebox-wasm](https://github.com/opengeos/whitebox-wasm) A geospatial toolkit that runs in the browser, with no server
- [geolibre-rust](https://github.com/opengeos/geolibre-rust) Geoprocessing tools compiled to WebAssembly (WASI) for GeoLibre
- [cog-tiler-wasm](https://github.com/opengeos/cog-tiler-wasm) Serverless Cloud Optimized GeoTIFF tiling in the browser
- [freestiler-wasm](https://github.com/opengeos/freestiler-wasm) GeoJSON to PMTiles vector tiles in the browser
- [martin-tile-utils-wasm](https://github.com/opengeos/martin-tile-utils-wasm) Tile format detection and web-mercator tile math in the browser

## 🐍 Python Packages

- [leafmap](https://github.com/opengeos/leafmap) Interactive mapping with minimal coding
- [geemap](https://github.com/gee-community/geemap) Google Earth Engine in Jupyter
- [anymap](https://github.com/opengeos/anymap) Interactive maps with anywidget and JavaScript mapping libraries
- [anymap-ts](https://github.com/opengeos/anymap-ts) Interactive maps with anywidget and TypeScript
- [mapwidget](https://github.com/opengeos/mapwidget) Jupyter widgets for Cesium, Mapbox, MapLibre, Leaflet, and OpenLayers
- [qgis-map](https://github.com/opengeos/qgis-map) A leafmap-like API for PyQGIS
- [geoai](https://github.com/opengeos/geoai) AI for geospatial data
- [segment-geospatial](https://github.com/opengeos/segment-geospatial) The Segment Anything Model for geospatial data
- [GeoAgent](https://github.com/opengeos/GeoAgent) A multimodal AI agent for geospatial analysis
- [HyperCoast](https://github.com/opengeos/HyperCoast) Hyperspectral data in coastal environments
- [lidar](https://github.com/opengeos/lidar) Delineating nested surface depressions from elevation data
- [whitebox-python](https://github.com/opengeos/whitebox-python) The Python frontend for WhiteboxTools
- [whiteboxgui](https://github.com/opengeos/whiteboxgui) An interactive WhiteboxTools GUI for Jupyter
- [open-buildings](https://github.com/opengeos/open-buildings) Tools for open building datasets
- [geospatial](https://github.com/opengeos/geospatial) Install a full geospatial stack with one command
- [geospatial-ml](https://github.com/opengeos/geospatial-ml) Install a geospatial and machine learning stack with one command
- [pygis](https://github.com/opengeos/pygis) Optional dependencies for geemap and leafmap

## 🤖 AI Agents

- [GeoAgent](https://github.com/opengeos/GeoAgent) A multimodal geospatial AI agent
- [OpenGeoAgent for QGIS](https://geoagent.gishub.org/qgis-plugin) GeoAgent as a QGIS plugin
- [maplibre-gl-geoagent](https://github.com/opengeos/maplibre-gl-geoagent) GeoAgent as a MapLibre plugin
- [gee-agents](https://github.com/opengeos/gee-agents) AI agents for Google Earth Engine
- [agentic-stac](https://github.com/opengeos/agentic-stac) AI agents for STAC catalogs
- [geoai-skills](https://github.com/opengeos/geoai-skills) A Claude Code plugin with GeoAI skills
- [qgis-whitebox-agent](https://github.com/opengeos/qgis-whitebox-agent) AI agents for WhiteboxTools in QGIS
- [cli-anything-qgis](https://github.com/opengeos/cli-anything-qgis) A command-line interface for QGIS

## 📊 Data Catalogs

- [geospatial-data-catalogs](https://github.com/opengeos/geospatial-data-catalogs) Open datasets on AWS, Earth Engine, Planetary Computer, NASA CMR, and STAC Index
- [Earth-Engine-Catalog](https://github.com/opengeos/Earth-Engine-Catalog) The Earth Engine data catalog
- [ee-tile-layers](https://github.com/opengeos/ee-tile-layers) Ready-to-use Earth Engine tile layers
- [Planetary-Computer-Catalog](https://github.com/opengeos/Planetary-Computer-Catalog) The Microsoft Planetary Computer catalog
- [NASA-Earth-Data](https://github.com/opengeos/NASA-Earth-Data) NASA Earth science data products
- [NASA-CMR-STAC](https://github.com/opengeos/NASA-CMR-STAC) Datasets on NASA's Common Metadata Repository
- [aws-open-data](https://github.com/opengeos/aws-open-data) Datasets in the AWS Open Data Program
- [aws-open-data-geo](https://github.com/opengeos/aws-open-data-geo) Geospatial datasets on AWS
- [aws-open-data-stac](https://github.com/opengeos/aws-open-data-stac) STAC endpoints for AWS Open Data
- [stac-index-catalogs](https://github.com/opengeos/stac-index-catalogs) STAC endpoints from stacindex.org
- [maxar-open-data](https://github.com/opengeos/maxar-open-data) Maxar Open Data footprints
- [planet-open-data](https://github.com/opengeos/planet-open-data) Planet Open Data footprints
- [datasets](https://github.com/opengeos/datasets) Public geospatial datasets
- [data](https://github.com/opengeos/data) Commonly used sample datasets

## 🌍 QGIS Plugins

- [Basemaps](https://github.com/opengeos/qgis-basemaps) Add basemaps to QGIS
- [CDSE](https://github.com/opengeos/qgis-cdse-plugin) Copernicus Data Space Ecosystem
- [Earth Engine Data Catalogs](https://github.com/opengeos/qgis-gee-data-catalogs-plugin) Search the Earth Engine and community catalogs
- [Geemap](https://github.com/opengeos/qgis-geemap-plugin) Google Earth Engine and geemap
- [GeoAI](https://github.com/opengeos/geoai) AI for geospatial data
- [HyperCoast](https://github.com/opengeos/HyperCoast) Hyperspectral data
- [Leafmap](https://github.com/opengeos/qgis-leafmap-plugin) leafmap in QGIS
- [Map](https://github.com/opengeos/qgis-map) A leafmap-like API for PyQGIS
- [Maxar Open Data](https://github.com/opengeos/qgis-maxar-plugin) Visualize Maxar Open Data
- [NASA Earthdata](https://github.com/opengeos/qgis-nasa-earthdata-plugin) Search and visualize NASA Earthdata
- [NASA OPERA](https://github.com/opengeos/qgis-nasa-opera-plugin) Search and visualize NASA OPERA data
- [Notebook](https://github.com/opengeos/qgis-notebook-plugin) Run Jupyter notebooks within QGIS
- [OpenGeoAgent](https://geoagent.gishub.org/qgis-plugin) A geospatial AI agent
- [SamGeo](https://github.com/opengeos/qgis-samgeo-plugin) Segment Anything for geospatial data
- [STAC](https://github.com/opengeos/qgis-stac-plugin) Search and download from STAC catalogs
- [Terminal](https://github.com/opengeos/qgis-terminal-plugin) An integrated terminal
- [Terrascope](https://github.com/opengeos/qgis-terrascope-plugin) The Terrascope STAC API
- [Timelapse](https://github.com/opengeos/qgis-timelapse-plugin) Timelapse animations with Earth Engine
- [Vantor Open Data](https://github.com/opengeos/qgis-vantor-plugin) Search and visualize Vantor Open Data
- [Wetland](https://github.com/opengeos/qgis-wetland-plugin) Wetland mapping
- [Whitebox AI Agent](https://github.com/opengeos/qgis-whitebox-agent) AI agents for WhiteboxTools
- [Plugin Template](https://github.com/opengeos/qgis-plugin-template) A template for new QGIS plugins

## 🗺️ MapLibre GL JS Plugins

- [maplibre-gl-components](https://github.com/opengeos/maplibre-gl-components) Legend, colorbar, and HTML controls
- [maplibre-gl-layer-control](https://github.com/opengeos/maplibre-gl-layer-control) A layer control with styling
- [maplibre-gl-layer-manager](https://github.com/opengeos/maplibre-gl-layer-manager) Manage map layers
- [maplibre-gl-basemap-control](https://github.com/opengeos/maplibre-gl-basemap-control) Search and switch public basemaps
- [maplibre-gl-geo-editor](https://github.com/opengeos/maplibre-gl-geo-editor) Create and edit geometries
- [maplibre-gl-swipe](https://github.com/opengeos/maplibre-gl-swipe) Compare two maps with a swipe
- [maplibre-gl-time-slider](https://github.com/opengeos/maplibre-gl-time-slider) Time series vector and raster data
- [maplibre-gl-streetview](https://github.com/opengeos/maplibre-gl-streetview) Google Street View and Mapillary
- [maplibre-gl-html-widget](https://github.com/opengeos/maplibre-gl-html-widget) Customizable HTML widgets
- [maplibre-gl-extend](https://github.com/opengeos/maplibre-gl-extend) Extended MapLibre functionality
- [maplibre-gl-lidar](https://github.com/opengeos/maplibre-gl-lidar) LiDAR point clouds
- [maplibre-gl-3d-tiles](https://github.com/opengeos/maplibre-gl-3d-tiles) 3D Tiles rendering
- [maplibre-gl-splat](https://github.com/opengeos/maplibre-gl-splat) 3D Gaussian splats
- [maplibre-gl-raster](https://github.com/opengeos/maplibre-gl-raster) Local and remote raster data
- [maplibre-gl-vector](https://github.com/opengeos/maplibre-gl-vector) Dynamic tiles from vector data
- [maplibre-gl-geoparquet](https://github.com/opengeos/maplibre-gl-geoparquet) GeoParquet visualization
- [maplibre-gl-duckdb](https://github.com/opengeos/maplibre-gl-duckdb) Query and visualize DuckDB data
- [maplibre-gl-storymaps](https://github.com/opengeos/maplibre-gl-storymaps) Scroll-driven story maps
- [maplibre-gl-earth-engine](https://github.com/opengeos/maplibre-gl-earth-engine) Google Earth Engine
- [maplibre-gl-planetary-computer](https://github.com/opengeos/maplibre-gl-planetary-computer) Microsoft Planetary Computer
- [maplibre-gl-nasa-earthdata](https://github.com/opengeos/maplibre-gl-nasa-earthdata) NASA GIBS imagery
- [maplibre-gl-usgs-lidar](https://github.com/opengeos/maplibre-gl-usgs-lidar) USGS 3DEP LiDAR viewer
- [maplibre-gl-noaa-lidar](https://github.com/opengeos/maplibre-gl-noaa-lidar) NOAA Coastal LiDAR viewer
- [maplibre-gl-overture-maps](https://github.com/opengeos/maplibre-gl-overture-maps) Overture Maps PMTiles
- [maplibre-gl-esri-wayback](https://github.com/opengeos/maplibre-gl-esri-wayback) Esri Wayback imagery
- [maplibre-gl-vantor](https://github.com/opengeos/maplibre-gl-vantor) Vantor Open Data
- [maplibre-gl-plugin-template](https://github.com/opengeos/maplibre-gl-plugin-template) A template for new MapLibre plugins
- [maplibre-gl-typescript-examples](https://github.com/opengeos/maplibre-gl-typescript-examples) MapLibre GL JS examples in TypeScript

## 📈 R Packages

- [whiteboxR](https://github.com/opengeos/whiteboxR) The R frontend for WhiteboxTools
- [geolibre-r](https://github.com/opengeos/geolibre-r) GeoLibre for R, Quarto, and Shiny

## 🔧 ArcGIS Toolboxes

- [WhiteboxTools-ArcGIS](https://github.com/opengeos/WhiteboxTools-ArcGIS) The ArcGIS toolbox for WhiteboxTools
- [Whitebox-Next-Gen-ArcGIS](https://github.com/opengeos/Whitebox-Next-Gen-ArcGIS) The ArcGIS frontend for Whitebox Next Gen

## 🌐 Web Apps and Templates

- [streamlit-geospatial](https://github.com/opengeos/streamlit-geospatial) A multi-page Streamlit app for geospatial
- [streamlit-map-template](https://github.com/opengeos/streamlit-map-template) A Streamlit template for maps
- [solara-geospatial](https://github.com/opengeos/solara-geospatial) Solara apps for geospatial
- [solara-geemap](https://github.com/opengeos/solara-geemap) An Earth Engine app with Solara and geemap
- [solara-maplibre](https://github.com/opengeos/solara-maplibre) A Solara template for MapLibre
- [solara-maxar](https://github.com/opengeos/solara-maxar) Maxar Open Data in Solara
- [solara-template](https://github.com/opengeos/solara-template) A template for Solara apps
- [voila-geospatial](https://github.com/opengeos/voila-geospatial) Voila apps for geospatial
- [geospatial-dataviz](https://github.com/opengeos/geospatial-dataviz) Interactive geospatial data visualization
- [surface-water-app](https://github.com/opengeos/surface-water-app) Mapping surface water dynamics
- [lidar-viewer](https://github.com/opengeos/lidar-viewer) A web-based LiDAR point cloud viewer
- [vite-maplibre-react](https://github.com/opengeos/vite-maplibre-react) A React template for MapLibre web maps
- [cookiecutter-pypackage](https://github.com/opengeos/cookiecutter-pypackage) A Python package template with MkDocs
- [myst-website-template](https://github.com/opengeos/myst-website-template) A template for MyST websites

## 📚 Learning Resources

- [Awesome-GEE](https://github.com/opengeos/Awesome-GEE) A curated list of Google Earth Engine resources
- [python-geospatial](https://github.com/opengeos/python-geospatial) Python packages for geospatial analysis with notebook examples
- [GeoAI-Tutorials](https://github.com/opengeos/GeoAI-Tutorials) Jupyter notebooks for GeoAI
- [pyqgis-cookbook](https://github.com/opengeos/pyqgis-cookbook) The PyQGIS cookbook as notebooks
- [NASA-OPERA](https://github.com/opengeos/NASA-OPERA) Educational resources for NASA OPERA data

## 🤝 Get Involved

- [Star and share](https://github.com/opengeos) Star the projects you find useful and tell others about them
- [Contribute](https://github.com/search?q=org%3Aopengeos+label%3A%22good+first+issue%22+state%3Aopen&type=issues) Bug reports, docs fixes, and pull requests are welcome; start with a good first issue
- [Host a project](https://github.com/opengeos/opengeos.github.io/discussions) Bring your open-source geospatial project to opengeos
- [Chat with us](https://discord.gg/UgZecTUq5P) Join the community on Discord or [Zulip](https://opengeos.zulipchat.com)
