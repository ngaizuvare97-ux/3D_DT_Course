# Midterm Assignment – Answer Sheet

**Student name:** _Elda Ngaizuvare_
**Date:** _16 December 2026_

## Preparation: existing Digital Twins

### Digital Twin: Proposed Municipal Office Building – Swakopmund, Namibia_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To develop a planning oriented 3D digital twin that visualises and assesses the placement of a proposed two-storey municipal office building adjacent to the existing Swakopmund municipal offices. It aims to support preliminary planning and decision-making before physical construction._ |
| What questions can it answer? | _Can the identified vacant site accommodate the proposed development? Is there sufficient space for parking and garages? How can vehicle accessibility and pedestrian connectivity be maintained? Can emergency access to the fire station remain uninterrupted? How compatible is the proposed building with the surrounding infrastructure?._ |
| What is positive? | _The digital twin provides a realistic 3D representation of the existing and proposed environments, allowing stakeholders to compare development scenarios before construction. It supports visual assessment of building placement, accessibility, parking, landscaping and environmental conditions. It also uses a cost-effective, non-coding workflow and can be manually updated when new information becomes available._ |
| What would you have done differently? | _I would incorporate high-resolution LiDAR or UAV data and verified municipal building measurements to improve spatial accuracy. I would also consider developing a web-based interactive platform to improve stakeholder accessibility and enable dynamic spatial queries, provided sufficient technical skills and resources were available._ |
| Who are the target audience and stakeholders? | _The primary target audience is the Swakopmund Municipality, particularly the Chief Executive Officer’s Office, Department of Engineering and Planning Services, and departments responsible for urban planning, infrastructure development, municipal administration, property management and Fire and Emergency services._ |
| How are outcomes measured? | _Outcomes will be measured using indicators such as development site area (m²), building footprint (m²), building height (m), gross floor area (m²), number of parking bays, building setbacks (m), pedestrian walking distances (m), road connectivity, emergency access obstructions and shaded areas. Existing and proposed development scenarios will also be compared visually in Twinmotion.._ |

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _Development of a 3D Digital Twin for the Visualisation and Placement of a Proposed Municipal Office Building in Swakopmund, Namibia.
Swakopmund is a coastal town in Namibia experiencing urban growth and increasing demand for municipal services. As the town continues to develop, the Swakopmund Municipality is required to accommodate additional administrative responsibilities, personnel and service delivery functions, creating a need for additional office space.

Having previously worked for the Swakopmund Municipality, I gained first-hand knowledge of its operational environment and office space challenges. Furthermore, the municipality's ambition to develop Swakopmund into a smart city presents an opportunity to explore innovative technologies that could support urban planning and municipal infrastructure development.

Traditional two-dimensional development plans provide information about building footprints, land boundaries and infrastructure. However, they may not adequately communicate the spatial relationships between proposed developments and their surrounding environments.

The area of interest is situated within the existing municipal precinct in Swakopmund. The surrounding environment includes the existing municipal offices, Swakopmund Fire Station, Ministry of Labour and Social Welfare, Daniel Kamho Avenue (C34), Rakotoka Street and Bismarck Street.

The proposed development will be located on vacant land east of the existing municipal offices and south of the fire station. The site was selected because of its proximity to existing municipal infrastructure, accessibility and potential to accommodate additional administrative facilities. The actual extent of the proposed development will be determined through spatial measurements in QGIS
<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/57223f4e-90be-4824-aff5-62ad38f87225" />._

**What is your Digital Twin goal?**

_The goal is to develop a planning-oriented 3D digital twin to visualise and assess the placement of a new municipal office building adjacent to the existing Swakopmund municipal offices.
The digital twin will provide a visual environment in which the proposed development can be examined and communicated before physical construction.
The primary decision question is how a proposed two-storey municipal office building can be integrated into the existing Swakopmund municipal precinct to accommodate increasing office space requirements while ensuring accessibility, adequate parking, pedestrian connectivity and uninterrupted emergency access.
The project is positioned at Stage 3 (3D static visualisation and design communication) of the digital twin maturity model (Masoumi et al., 2023). It supports preliminary planning rather than real-time operational monitoring or statutory development approval._

**What questions can your Digital Twin answer?**

- _•	Can the identified vacant site accommodate the proposed municipal office building and associated infrastructure?
•	How can the proposed building be integrated into the existing municipal precinct?
•	Can the proposed staff parking, visitor parking and garages be accommodated within the development site?
•	How can vehicle accessibility and internal road circulation be maintained?
•	How can pedestrian connectivity between the existing and proposed municipal offices be improved?
•	Can the fire station's rear entrance remain accessible and unobstructed?
•	How compatible is the proposed building with existing buildings in terms of height, placement and separation?
•	How will sunlight, shadows and shaded areas influence the proposed development?
•	What are the spatial and visual differences between the existing and proposed development scenarios?
._

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Chief Executive Officer's Office_ | _Municipal executive management._ | _Additional office accommodation and improved administrative capacity._ | _Clear visualisation of the proposed development._ | _Medium – familiarity with municipal development plans_ | _High – municipal administration_ |
| _Department of Engineering and Planning Services_ | _Officials responsible for infrastructure and spatial planning._ | _Appropriate building placement and functional infrastructure._ | _Site dimensions, building placement, road connectivity and accessibility._ | _High – technical spatial knowledge_ | _High – infrastructure and urban planning_ |
| _Municipal Administration_ | _Officials responsible for administrative functions._ | _Adequate office accommodation._ | _Representation of the proposed office building and its relationship with existing facilities._ | _Low – primarily administrative responsibilities_ | _High – municipal operational requirements_ |
| _Property Management_ | _Officials responsible for municipal land and properties._ | _Efficient utilisation of municipal land._ | _Development boundaries, building footprint and accommodation capacity._ | _Medium – familiarity with property and cadastral information_ | _High – municipal administration_ |
| _Fire and Emergency Services_ | _Officials responsible for emergency response._ | _Uninterrupted emergency vehicle circulation._ | _Visualisation of access routes and potential obstructions._ | _Medium – familiarity with operational maps_ | _High – emergency operations_ |
**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

_Following the backward-chaining approach of Cárdenas-León et al. (2026a), the requirements and functionalities are derived from the decision question and anticipated user needs.
Users expect the digital twin to demonstrate whether the identified site can accommodate the proposed municipal office development without negatively affecting the functionality of the existing municipal precinct.
The conceptual site layout will incorporate the following components:
Component	Proposed specification
Municipal office building	Two storeys
Building footprint	Approximately 2,000–2,500 m²
Staff parking	Approximately 50 shaded parking bays
Visitor parking	Approximately 60 bays
Garages	10 bays
Main access	Rakotoka Street through the existing access road
Internal circulation	Two-way road network
Pedestrian connectivity	Connection to existing municipal offices
Emergency access	Retention of the fire station's rear entrance
Landscaping	Vegetation, shaded areas and pedestrian walkways
The proposed dimensions and parking capacities will be verified during the modelling process.
._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Example: Shaded sidewalks_ | _Sidewalk in shade at 15:00, measured with a 3D GIS shadow analysis._ | _% of sidewalk length_ | _Monthly_ |
| _Development site area_ | _Calculate the available development area using QGIS._ | _m²_ | _Before modelling and following boundary revisions._ |
| _Building footprint_ | _Measure the proposed footprint against the target of 2,000–2,500 m².._ | _m²._ | _Each design revision._ |
| _Building setbacks_ | _Measure distances between the proposed building and development boundaries._ | _Metres._ | _Each design revision._ |
| _Building height_ | _Measure the proposed building height and compare it with surrounding building.._ | _Meters._ | _Each design revision._ |
| _Number of storeys_ | _Confirm the proposed two-storey configuration._ | _Number of storeys._ | _Each design revision._ |
| _Gross floor area_ | _Calculate the combined floor area of the proposed building._ | _m²._ | _Each design revision._ |
| _Staff parking capacity_ | _Count the proposed approximately 50 staff parking bays._ | _Number of bays._ | _Each layout revision._ |
| _Visitor parking capacity_ | _Count the proposed approximately 60 visitor parking bays._ | _Number of bays._ | _Each layout revision._ |
| _Garage capacity_ | _Count the proposed 10 garage bays._ | _Number of bays._ | _Each Layout revision._ |
| _Building footprint_ | _Measure the proposed footprint against the target of 2,000–2,500 m².._ | _m²._ | _Each design revision._ |
| _Building footprint_ | _Measure the proposed footprint against the target of 2,000–2,500 m².._ | _m²._ | _Each design revision._ |
| _Building footprint_ | _Measure the proposed footprint against the target of 2,000–2,500 m².._ | _m²._ | _Each design revision._ |


Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _Building footprints_ | _Represent existing building locations and geometry._ | _Partly._ | _Open data._ | _OpenStreetMap._ | _Extract using QuickOSM in QGIS._ |
| _Building heights_ | _Determine extrusion heights and building proportions._ | _Partly._ | _Municipal data or documented estimates._ | _Municipal records and photographs._ | _Request records or estimate heights using available references._ |
| _Elevation data_ | _Generate the terrain surface._ | _Yes._ | _Open Data._ | _Copernicus DEM or SRTM._ | _Download elevation datasets covering the area of interest._ |
| _Road network_ | _Represent existing roads and internal circulation._ | _Partly._ | _Open and municipal data._ | _OpenStreetMap and municipal records._ | _Extract road networks and verify connectivity._ |
| Cadastral boundaries_ | _Determine the development site's extent._ | _Partly._ | _Municipal controlled data._ | _Swakopmund Municipality._ | _Request cadastral information._ |
| _Satellite imagery_ | _Provide visual reference for existing infrastructure._ | _Yes._ | _Proprietary._ | _Google Earth._ | _Inspect available satellite imagery._ |
| _Parking facilities_ | _Represent existing and proposed parking arrangements._ | _Partly._ | _Municipal and self generated data._ | _Municipal records and visual interpretation._ | _Digitise parking areas and assign capacities._ |
| _Proposed development_ | _Represent the proposed building and infrastructure._ | _Partly._ | _self-generated._ | _Final conceptual site layout._ | _Develop building and infrastructure models in Blender._ |
| _Vegetation_ | _Represent existing and proposed landscaping._ | _Partly._ | _Reference data and licensed assets._ | _Reference imagery and Twinmotion._ | _Incorporate suitable vegetation assets._ |

OpenStreetMap data will be used in accordance with the Open Database Licence (ODbL). Municipal datasets will be subject to availability and permission from the relevant authorities.
Google Earth imagery will primarily serve as a visual reference, with publication and redistribution subject to applicable licensing conditions. Where high-resolution elevation data, LiDAR or UAV imagery are unavailable, open elevation datasets and simplified building representations will be used, with their limitations documented. The AI-assisted conceptual sketch will be treated as an illustrative development proposal rather than an authoritative or surveyed site plan.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_The datasets will interact through their geographical locations and spatial relationships within the selected municipal precinct.
All spatial datasets will be transformed into a consistent projected coordinate reference system, WGS 84 / UTM Zone 33S (EPSG:32733).
Building footprints will be combined with available or estimated building heights to generate three-dimensional building representations. Elevation data will provide the terrain surface upon which buildings and infrastructure will be positioned.
Cadastral boundaries will guide the placement of the proposed municipal office building, parking facilities and internal circulation routes.
Road networks will interact with parking areas, building entrances and pedestrian walkways to assess accessibility and connectivity. The existing fire station's rear entrance will provide an important constraint when modelling the internal road network.
The existing and proposed environments will be integrated into Twinmotion to support scenario comparison, environmental visualisation and preliminary assessment of the proposed development.
Data updates will initially be manual whenever new municipal records, building information or development proposals become available.
._

### 3.2 How can you process the data?

_The project adopts a desktop-based architecture consisting of five components: data sources, storage, processing, services and user interface.
The methodology builds upon the non-coding Track A workflow using QGIS, TerreSculptor, Blender and Twinmotion.
Spatial data preparation
QGIS will be used to define the area of interest, collect geographical datasets, harmonise coordinate systems and prepare building footprints, roads and elevation data. The proposed development boundary will be digitised and measured before modelling begins.
Terrain generation
Elevation data obtained from the Copernicus Digital Elevation Model (DEM) or Shuttle Radar Topography Mission (SRTM) will be processed into a suitable heightmap and imported into TerreSculptor to generate the terrain surface.
Three-dimensional modelling
Existing context buildings will be represented at Level of Detail 1 (LoD1), using extruded footprints with available or estimated heights. Additional roof and architectural details will be incorporated into the existing municipal offices and fire station where reliable information is available.
The proposed municipal office building will be represented at a simplified Level of Detail 2 (LoD2), consisting of a two-storey courtyard or corner volume with a roof parapet.
Higher levels of detail would increase modelling time and file size without significantly improving the user's ability to assess building placement, spatial compatibility or emergency accessibility.
Visualisation and validation
The existing and proposed environments will be imported into Twinmotion. Materials, lighting, vegetation and other visual elements will be incorporated to improve realism.
Two scenarios will be developed:
•	Scenario 1: Existing municipal precinct without the proposed development.
•	Scenario 2: Municipal precinct incorporating the proposed office building and associated infrastructure.
The models will be compared against available spatial datasets and reference imagery to assess geographical alignment, building placement and road connectivity.
._

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<<img width="901" height="525" alt="image" src="https://github.com/user-attachments/assets/dce07b0d-f313-47df-88b9-e06d0fabe2e1" />
!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Data collection_ | _Extract building footprints and road networks._ | _QGIS / QuickOSM._ | _Access to open geographical datasets._ |
| _Data storage_ | _Store spatial datasets and 3D files locally._ | _GeoPackage, GeoTIFF and CSV._ | _Supports organised data management._ |
| _Spatial preparation_ | _Reproject, clip and validate datasets._ | _QGIS._ | _Ensures geographical consistency._ |
| _Spatial measurements_ | _Calculate site area, footprint and distances._ | _QGIS._ | _Supports assessment of development requirements._ |
| _Terrain generation_ | _Generate terrain from elevation heightmaps._ | _TerreSculptor._ | _Supports non-coding terrain generation._ |
| _Existing building modelling_ | _Extrude footprints at LoD1._ | _Blender._ | _Provides sufficient contextual detail._ |
| _Proposed building modelling_ | _Simplified LoD2 modelling._ | _Blender._ | _Supports building placement and height assessment._ |
| _Infrastructure modelling_ | _Model parking, garages, roads and walkways._ | _Blender._ | _Represents proposed development components._ |
| _Model exchange_ | _Export and import compatible files._ | _FBX / glTF 2.0._ | _Supports interoperability._ |
| _Environmental visualisation_ | _Apply materials, vegetation and lighting._ | _Twinmotion._ | _Improves visual realism._ |
| _Scenario comparison_ | _Compare existing and proposed conditions._ | _Twinmotion._ | _Supports preliminary decision-making._ |
| _Validation_ | _Compare models against available spatial datasets._ | _QGIS / Blender._ | _Identifies spatial inconsistencies._ |
| _Final presentation_ | _Interactive presentation and animated fly-through._ | _Twinmotion._ | _Communicates the proposed development._ |


## 4. Insights

### 4.1 UI mockup

The user interface will consist of a Twinmotion interactive presentation and exported MP4 fly-through, with the following planned views:
View	Description
View 1: Aerial overview	Shows the proposed two-storey office building within the existing municipal precinct.
View 2: Rakotoka Street	Shows the main access, visitor parking and building frontage.
View 3: Bismarck Street	Shows the proposed building elevation and relationship with the surrounding road network.
View 4: Fire station rear entrance	Shows the retained access route and potential emergency circulation conflicts.
View 5: Pedestrian connection	Shows the walkway connecting the existing and proposed municipal offices.
View 6: Before-and-after comparison	Compares the existing vacant plot with the proposed development.
Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Users will interact with the digital twin through a Twinmotion interactive presentation, allowing navigation through aerial and street-level perspectives.
Predefined viewpoints will enable users to examine building placement, parking facilities, pedestrian connections and emergency accessibility.
The existing and proposed development scenarios will allow users to compare spatial changes resulting from the proposed development.
An animated MP4 fly-through will provide an alternative presentation format for communicating the proposed development.
The model will be updated manually when new information becomes available. Real-time sensor integration, automated traffic simulation and detailed structural analysis fall outside the scope of this project.
._

**What are the expected outcomes?**

_The project is expected to demonstrate how 3D digital twin technology can support municipal infrastructure planning and the communication of proposed developments.
The anticipated deliverables include:
•	Prepared geographical datasets.
•	A three-dimensional model of the existing municipal precinct.
•	A proposed municipal office development scenario.
•	An interactive Twinmotion presentation.
•	Rendered images and an animated MP4 fly-through.
•	An interoperable 3D model in glTF 2.0 format.
The minimum viable output will consist of a geographically consistent 3D model showing the proposed municipal office building, parking arrangements, access roads and surrounding infrastructure.
By integrating geographical information, three-dimensional modelling and realistic visualisation, the project will provide a preliminary decision-support environment for evaluating additional municipal office space in Swakopmund.
It can also establish a foundation for future digital twin applications supporting the municipality's broader smart city ambitions
._
