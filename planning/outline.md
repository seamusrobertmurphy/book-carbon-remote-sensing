---
title: "Remote Sensing for Forest Carbon Accounting"
subtitle: "Working chapter outline, 14 December 2026"
---

Each chapter answers one question an auditor asks. Two case studies run through every chapter side by side. The first is the Creek Fire of September 2020 at Soaproot Saddle, California. The second is Rondonia, Brazil. Word counts are for the earlier drafts each chapter draws on, including code. The verifier's own rules are ISO 14065:2020, which applies ISO/IEC 17029:2019 to bodies that validate and verify environmental information.

## 1. Area

Where is the project, and how far off can a coordinate be?

Covers. The study area findings verifiers raise most often against client submissions, one section per finding. Each section gives the cause, the check and the fix. Credits scale with hectares, so an error in area passes straight into the credits.

Sections.

1. Study Area. Both case sites. Boundary and area checks are desk work, the remote verification that ISO 14064-5:2026 guides. That standard applies where a verifier finds no site visit is needed under ISO 14064-3:2019, clause 6.1.4.2. Its abstract describes audit methods, not remote sensing.
2. Simple Features. ISO 19125-1:2004, reconfirmed in 2023 and also published by the OGC as Simple Feature Access, sets the geometry rules every GIS reads. The OGC is splitting it into three parts, the geometry rules, WKT and WKB, with no rule changes. The SQL part, ISO 19125-2, was withdrawn in 2018 and replaced by ISO/IEC 13249-3:2016. Each finding below is solved by one of its rules. These are the coordinate system code on every geometry, the overlap test, the validity rules, exact binary storage and the difference operation.
3. Untraced Projection. Old shapefiles whose original projection cannot be traced, old against new datums, datum versions, and wrong zone or units. The same coordinates move 84.8 m at Soaproot Saddle, NAD27 against NAD83, and 72.8 m in Rondonia, SAD69 against SIRGAS 2000. The fix asked of clients is the source survey file, or a re-export carrying its coordinate system. ISO 19111:2019, with Amendments 1 (2021) and 2 (2023), governs coordinate systems and the conversions between them. ISO 19162:2019, with Amendment 1 (2023), defines WKT2, the full written record of a coordinate system that old .prj files lack.
4. Public Land Overlap. Boundaries checked against public land at both sites.
5. Slivers and Holes. The validity rules and the overlap tests (DE-9IM) from the lwgeom gist.
6. Area Disputes. GIS area against deed area, projection distortion, the 28 ha gap between sphere and ellipsoid, and the half metre lost through WKT, with the geometry engines behind each.
7. Excluded Land. Removing roads, water and non-forest from the eligible area.
8. GPS Field Checks. The June 2021 test of a real-time receiver, the Juniper Geode, against a post-processed one as the worked demonstration. Accuracy is reported under ISO 19157-1:2023, which replaced ISO 19157:2013. Positioning devices are described under ISO 19116:2025, which replaced the 2019 edition.
9. Geoid and Ellipsoid. Last, and for continental scales only. ISO 19161-1:2020 covers the International Terrestrial Reference System, and ISO 19127:2019 the geodetic register.

The submission and documentation boxes merge into one checklist at the end. It asks for the lineage of every boundary, recorded under ISO 19115-1:2014 with Amendments 1 (2018) and 2 (2020).

Cases. Both still to be built. The datum shifts above are computed for both sites. The draft runs on the ForestGEO plot in Virginia.

Exists. A full draft, 4,653 words in fifteen sections, to be cut to the nine above. The lwgeom gist.

## 2. Field Measurement

Are the plots where the map says, and how do plot designs fare in a field audit?

Covers. Plot sampling designs, fixed against variable radius, and their risks in field audits by the years since the last measurement. Variable radius plots tend to fail more often where the last measurement is over four years old, because leaning or fallen trees move in or out of the plot. Failed plots extend the audit until the t-test or sequential sampling the programme requires is met. Field audits, and airborne lidar.

Cases. Soaproot Saddle, where every stem is mapped, so both plot designs can be laid over the same trees. Rondonia, from the Jamari inventory plots, still to be obtained.

Standards. ISO 14064-5:2026 on verification done remotely, set against the site visit. ISO/TS 19159-2:2016 on calibrating airborne lidar.

Exists. Drafts on plot design and airborne lidar, 9,040 words, and the lidar ebook.

## 3. Classification

Did the model classify the right area?

Covers. Forest types mapped from Sentinel-2, accuracy assessment, and the delineation of organic soils, peatlands and wetlands.

Cases. Rondonia, with a land cover map, 2,032 validation points and Wetland and Seasonally flooded classes. Soaproot Saddle still to be built.

Standards. ISO/TS 19159-1:2014 and ISO/TS 19159-3:2018 on calibrating optical and radar sensors. ISO 19144-2:2023, the Land Cover Meta Language, for defining land cover classes.

Exists. Drafts on reflectance and activity data, 8,798 words, and the uncertainty ebook's activity data chapter.

## 4. Biomass

How much of the carbon stock is the allometric model rather than the trees?

Covers. Allometry, its validation, and generic against species-specific equations. The chapter ends on a wall-to-wall biomass map and its RMSE, which carry into the emissions chapter.

Cases. Soaproot Saddle for species equations under lidar. Rondonia for generic tropical equations on the Jamari plots.

Exists. Drafts on allometry and lidar calibration, 3,573 words, and the uncertainty ebook's allometry chapter.

## 5. Emissions

What were the baseline emissions, and what are the reporting emissions?

Covers. Image time series, baseline and emissions modelling and auditing, and demonstrations with the Forest Vegetation Simulator. Emission factors, including below-ground biomass and organic soils, wetland emission factors, the IPCC flux-based method for rewetting, and the IPCC stock change method with its 20-year regrowth and inventory period. Sources the IPCC treats as high risk for their uncertainty, being organic soil carbon, the Brazilian soil bias, forest fire combustion, slash and burn conversion, certain non-CO2 gases, post-fire regrowth, snag decay and the mortality curves of different species.

Cases. The Creek Fire for combustion, snags, mortality and regrowth. Rondonia for slash and burn, soils and wetlands.

Exists. Drafts on time series, emission factors and baselines, 8,932 words. The time series draft uses simulated data and needs a real image series.

## 6. Additionality

Would the carbon have been kept without the project?

Covers. Net present value, pricing and feasibility, with a comparative property analysis.

Cases. Still to be chosen.

Exists. Nothing yet.

## 7. Risk

Where is the emissions figure most likely to be wrong, or lost?

Covers. Disturbance, risk indexes, reversals and buffer pool designs.

Cases. The Creek Fire as a reversal. Rondonia for deforestation risk.

Exists. A draft on disturbance and risk, 3,036 words.

## 8. Uncertainty

Which case carries more uncertainty, and where?

Covers. The uncertainty metrics of chapters 1 to 7 compared between the Creek Fire and Rondonia projects.

Cases. Both.

Exists. A full draft, 4,808 words, and the uncertainty ebook.
