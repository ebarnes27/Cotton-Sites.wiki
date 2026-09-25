Welcome to the **Cotton-Sites** wiki: a curated list of open-source code and datasets for cotton production research, including robotics, machine vision, phenotyping, and crop modeling.

**Contents**
- [Farm data standards and module tracking](#farm-data-standards-and-module-tracking)
- [Weed identification and control](#weed-identification-and-control)
- [Plastic contamination detection](#plastic-contamination-detection)
- [Phenotyping, phenology, and canopy sensing](#phenotyping-phenology-and-canopy-sensing)
- [Robotic harvest](#robotic-harvest)
- [Crop models and decision tools](#crop-models-and-decision-tools)

---

## Farm data standards and module tracking

- **ADAPT cotton plugins**
  - Harvest data: [CottonHarvesterHIDFileImportPlugin](https://github.com/ADAPT/CottonHarvesterHIDFileImportPlugin)
  - Quality (classing) data: [CottonClassingDatabaseFileImportPlugin](https://github.com/ADAPT/CottonClassingDatabaseFileImportPlugin)
- **RFID tools for cotton module management, field to gin**
  - Code: [bohntech on GitHub](https://github.com/bohntech/)
  - Electronic Module Management System (EMMS) software: [Zenodo record 14895092](https://zenodo.org/records/14895092)

## Weed identification and control

- **CottonWeedID15**: deep learning models for classifying 15 common weeds in southern U.S. cotton production systems.
  - Code: [derekabc/cottonweeds](https://github.com/derekabc/cottonweeds)
  - Paper: [arXiv:2110.04960](https://arxiv.org/abs/2110.04960)
  - Image dataset: [Kaggle – cottonweedid15](https://www.kaggle.com/yuzhenlu/cottonweedid15)
- **Weed-AI (Australia)**: open weed image database.
  - Database: [weed-ai.sydney.edu.au](https://weed-ai.sydney.edu.au/explore)
  - Code: [Weed-AI/Weed-AI](https://github.com/Weed-AI/Weed-AI)
- **OpenWeedLocator (OWL)**: a low-cost, DIY weed detector for site-specific weed control. OWL runs weed detection on a Raspberry Pi with a relay control board in a custom case, so it can drive any 12 V solenoid, relay, light, or other device.
  - Code: [geezacoleman/OpenWeedLocator](https://github.com/geezacoleman/OpenWeedLocator)

## Plastic contamination detection

- **Plastic contamination detection at the gin** – Mathew Pelletier, USDA-ARS Lubbock
  - Code: [Cotton-Engineering on GitHub](https://github.com/Cotton-Engineering)
  - Training images: 6,000 hand-classified images from a cotton gin stand in four classes (cotton, empty tray, plastic, hand intrusion). [Zenodo record 12104349](https://zenodo.org/records/12104349)
- **Agricultural Contamination Elements (ACE) dataset** – Donohoe et al., USDA-ARS Stoneville
  - Annotated images in four classes: bag (plastic bags and thin plastic sheet), bottle, can, and trash (any non-cotton object outside the other classes).
  - Article: [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S2352340926002799)
- **Plastic bags in cotton fields: ground and aerial image datasets** – Gharakhani et al., Mississippi State University
  - Ground level: [Kaggle – plastic contaminant on cotton field](https://www.kaggle.com/datasets/sazedurrahman97/plastic-contaminant-on-cotton-field-dataset)
  - UAV: [Kaggle – plastic](https://www.kaggle.com/datasets/mdsazedurrahman98/plastic)

## Phenotyping, phenology, and canopy sensing

- **Cotton phenology image dataset (Greece)**: [Agri-Hub/cotton-phenology-dataset](https://github.com/Agri-Hub/cotton-phenology-dataset)
- **Cotton phenotyping pipeline**: Python pipeline that converts cotton RGB field images into leaf greenness indices. [AminNasiri63/CottonPhenotypingPipeline](https://github.com/AminNasiri63/CottonPhenotypingPipeline)
- **3D plant part segmentation**: PlantCloud annotation tool plus links to a cotton plant-part segmentation LiDAR dataset. [UGA-BSAIL/plant_3d_deep_learning](https://github.com/UGA-BSAIL/plant_3d_deep_learning)
- **TexCot22 dataset**: cotton crop video sequences for training and testing multi-object tracking methods (created without Cotton Incorporated funding).
  - Dataset: [Texas Data Repository](https://dataverse.tdl.org/dataset.xhtml?persistentId=doi:10.18738/T8/5M9NCI)
  - Project page: [NTrack](https://robotic-vision-lab.github.io/ntrack)
- **Canopy reflectance model, geospatial tools for HTP data, and GIS tools** – Kelly Thorp, USDA-ARS Maricopa: [kthorp on GitHub](https://github.com/kthorp)
- **LiDAR code for canopy mapping and boll counts** – Andy French, USDA-ARS Maricopa
  - LiDAR code: [anfrench/hello-world](https://github.com/anfrench/hello-world)
  - Evapotranspiration routines: [anfrench on GitHub](https://github.com/anfrench)

## Robotic harvest

- **Cotton-picking robot machine vision** – Kadeghe Fue and Glen Rains, University of Georgia–Tifton: [UGA-AgRobotics/cotton_picking_robot_vision](https://github.com/UGA-AgRobotics/cotton_picking_robot_vision)

## Crop models and decision tools

- **GOSSYM–2DSOIL**: USDA GOSSYM cotton model merged with 2DSOIL. [USDA-ARS-ACSL/GOSSYM-2DSOIL](https://github.com/USDA-ARS-ACSL/GOSSYM-2DSOIL)
- **Cotton growing degree day phenology dataset**: [Harvard Dataverse, doi:10.7910/DVN/AXPN1U](https://doi.org/10.7910/DVN/AXPN1U)
- **Autonomous vs. status quo cotton harvest**: R Shiny app for harvest machinery decisions. [spaceplowboy/autonomousCottonHarvest](https://github.com/spaceplowboy/autonomousCottonHarvest)
- **Days suitable for field work (peanut example)** – Jason Ward, NCSU; Terry Griffin, KSU: [advancedag/DSFW_Peanuts](https://github.com/advancedag/DSFW_Peanuts)