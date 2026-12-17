---
title: IGN Change Detection Roadmap (EN)
publish: true
---
# IGN Technology Roadmap 2025–2035: Change Detection — English version
*Source: IGN, “Feuille de route technologique 2025-2035 – Détection de changements”, May 2025, 7 pages.*[*https://www.ign.fr/files/default/2025-06/Feuille-de-route-IGN-Detection-de-changements.pdf*](https://www.ign.fr/files/default/2025-06/Feuille-de-route-IGN-Detection-de-changements.pdf)
*This is a close English rendering of the roadmap, section by section, written in my own words rather than a word-for-word translation. For exact wording (e.g. to quote in a paper), refer to the French original.*

---
## Introduction
IGN produces and maintains many databases for national public policy and for local partners, and change detection has been central to keeping them up to date for decades. Automation began a few years ago; today, more data sources and acquisition means, plus progress in automatic change detection, open new opportunities. IGN has already run innovation, industrialisation and research projects on the topic and wants to continue, in order to:
- improve how current its topographic and thematic databases are;
- map phenomena that show up as change;
- move from describing the territory as a series of dated snapshots (“vintages”) to **monitoring its evolution**, aiming at **“continuous mapping”** of the territory.

The roadmap sets out a vision and objectives for 2025–2035 and identifies the methods, techniques, organisation, developments and R&I projects needed. It is a living document, to be adjusted as work and science progress.
> **Out of scope:** automatic digitisation (vectorisation) is a major time-saver for production but is handled elsewhere at IGN.

---
## I. Definitions
**Change:** any *significant* evolution of the territory between two given dates, judged against the specifications of one or more reference datasets (*référentiels*) and relative to an initial state. A change can also be a significant departure of an object or group of objects from behaviour considered normal in the statistical sense.
Consequence: what counts as a change **depends on the chosen representation of the territory** (the “nominal terrain” defined by the specifications). There is therefore no generic or absolute change, nor a universal method.
**Automatic change detection methods:** all computational methods that detect an evolution of the territory between two dates without human intervention. The field is broad because of the variety of:
- **inputs:** optical imagery, radar, 3D, text, time series, etc.;
- **method types:** machine learning, statistics, rule-based methods, simulation, etc.;
- **outputs:** point alerts, segments, semantic labelling.

---
## II. Challenges specific to IGN
As a national public body, IGN faces particular difficulties:
- **Several themes in one dataset.** IGN’s reference datasets usually combine themes (buildings, vegetation, hydrography…), and updating isn’t fully split by theme, whereas current methods work best when built for one theme.
- **Several datasets at different observation scales.** The same theme is observed at different levels of detail depending on the dataset (e.g. hedgerows need much finer tracking than land cover). Each dataset has its own specifications, so a change for one may not be a change for another.
- **Full national coverage.** Methods must be robust to regional specificities (especially the overseas departments and regions) and economical in computing time.

Difficulty increases with the desired spatial and semantic resolution and with the differences between the sources being compared. Many obstacles in operational projects are active research topics (AI, remote sensing, statistics, numerical simulation), so they matter both for IGN’s needs and scientifically.

---
## III. General objectives at 3, 5 and 10 years
The roadmap combines short-term actions with scientific and forward-looking actions that must start early.
### Within 3 years
1. Keep developing automatic change-detection products based on **single-source comparison**, dedicated to updating the reference datasets, using the variety of available sources (images, time series, text, internal or partner data).
2. Apply change detection to a first set of identified, priority **thematic productions**.

### Within 5 years
3. Provide IGN teams and external collaborators with suitable **tools to access sources and change reports**¹, with easier querying and visualisation.
4. Implement new automatic methods for **multi-source** change detection².
5. Continue developing change-related thematic products.
6. Use change detection to **guide acquisitions and carry out targeted updates**, notably to increase update frequency.

### Within 10 years
7. Automatic change detection is **fully industrialised**, linked with automatic digitisation, so production relies entirely on these tools and technicians focus on higher-value tasks.
8. Be able to apply new methods to **heterogeneous** data and to **ultra-high spatial and semantic resolution** data.

These goals fit a paradigm shift for IGN as “mapmaker of the Anthropocene”: tracking territorial dynamics through long time series of changes, fully exploiting data history, and potentially simulating future changes. IGN’s labs will run research projects on the technological barriers with their scientific partners.
¹ *Change reports (signalements): change information from various channels (partners, document monitoring, field surveys, etc.).*
² *Multi-source: joint use of data from different sensors and acquisition platforms.*

---
## IV. Detailed recommendations (20 measures)
### A. Make change detection easier to implement within internal databases
**Measure 1 — Converge the definitions of objects across IGN’s databases.**
Harmonising dataset specifications, production processes and data historisation would make automation easier. Shared object definitions would allow change detection on those objects to be pooled. This interoperability is to be promoted in future internal datasets and externally through standardised definitions.
**Measure 2 — Make better use of object history and original sources.**
Make history and differentials (diffs) easier to access, and be able to tell whether a database modification reflects a **real change in the territory or not**. Metadata should be as accessible as the data, to avoid breaks between database states and make specification changes automatically usable.
### B. Make the most of sources and steer future production chains
**Measure 3 — Exploit internal sources fully.**
IGN masters several sources (very-high-resolution³ aerial and satellite optical imagery, DSMs, LiDAR), already the priority inputs for its change-detection methods. Experiments are planned on different forms of VHR/metric imagery (true orthophotos⁴, oriented images), on **DSM differencing** and on **3D data**. Longer term: define the prerequisites for using each source well and steer future production chains towards the most relevant data, internal or external.
**Measure 4 — Integrate other available georeferenced sources.**
Sources such as Sentinel-1 and -2 or Pléiades Neo can raise observation frequency and add information. Research at IGN shows GNSS data is useful for detecting tracks via activity data (paths, roads, usage) and movements of geodetic markers. Street-level imagery (Panoramax) can help, e.g. in urban areas. The **Digital Twin of France and its Territories** could become a platform for exchanging change information.
**Measure 5 — Prepare for the future: source interoperability and sensor watch.**
With sensors diversifying, keep an active watch on upcoming sources, assess their usefulness, favour durable ones and make processes more **agnostic to input data**. Pre-processing (georeferencing, normalisation, filtering, matching, cleaning) is key to better change detection.
³ *VHR (THRS): resolution under 1 m, typically 10–50 cm at IGN.*
⁴ *True orthophoto: image corrected for perspective distortion of 3D objects, so each ground point is seen vertically.*
### C. Speed up and rationalise dataset updates
Change detection speeds up **investigation**⁵. AI models for imagery, LiDAR or text could assist production technicians by filtering out areas that don’t need checking or reducing time spent per area.
**Measure 6 — Invest heavily in maturing high-resolution automatic change detection to speed up visual investigation.**
AI methods (single-date land-cover models) show promising results on some classes, some already operational. The proposal is to invest (people and annotations) in change detection from **pairs of VHR images** for updating IGN’s key datasets. Longer term: very high resolution (down to 5 cm), multi-theme detection with **comparison against vector databases**. Interactive change capture will be studied, opening the topic of **active learning** for change detection.
**Measure 7 — Take up text as a source of change detection.**
Text is the second major lever. Monitoring many documents is complex and time-consuming, but early work is promising (rule-based methods on the BOAMP public-procurement bulletin, large language models for free text). Methods are to be developed, made robust and industrialised. Research may cover multimodal LLMs for geographic information (raster and vector) and data harvesting. IGN will encourage standardised online sharing of administrative documents from local authorities and state services.
**Measure 8 — Use change detection to plan acquisitions.**
Change detection could allow continuous updating of most datasets from heterogeneous, even less precise, sources, combined with a regular exhaustive update every X years depending on the dataset. Targeted acquisitions would be guided by a **multi-source “evolvability” score** (amount and impact of change). Priority: the most expensive raster datasets (PCRS, LiDAR HD), then IGN datasets more generally.
**Measure 9 — Acquire well-designed tools suited to change detection.**
New tools are needed for updating datasets, especially for: visual investigation across multi-source information, annotating AI training data, **vector data matching**, and aggregating text sources. These tools are a chance to industrialise research results, notably on data matching.
**Measure 10 — Put change detection at the heart of dataset production.**
Consider the opportunities and constraints of change detection from the specification stage of future datasets and when designing update processes, even if not implemented at the start.
⁵ *Investigation: exhaustively going over a whole area and adding alerts where changes are found (image- or text-based).*
### D. Share change information internally to pool efforts
**Measure 11 — Develop tools for sharing change information.**
Make change reports and **differentials between data vintages** easy to access across production chains for reuse, with access to source data for verification and filtering tools (geometric, semantic, etc.). Eventually, a **spatio-temporal querying** tool could be developed and opened externally.
**Measure 12 — Put change detection at the heart of collaborative work.**
Use change-information sharing to grow collaboration: partners help with updates using common tools, which encourages them to use the same reference data as IGN. This requires encouraging external change reports, direct writing into the database, and sharing IGN’s reports, differentials and product specifications.
### E. Use change detection to make sense of territorial evolution and strengthen IGN’s position
Change-detection methods can be used to study how phenomena evolve, analyse **object trajectories over time**, add semantics to changes, or even attribute causes. IGN can be a key player by:
- releasing change-detection products (IGN’s or others’) to public bodies:
	- a product raising **unit change alerts** between new acquired data and a given dataset state or new acquisition;
	- a product **aggregating information** into a measure of a territory’s evolvability;
- using change analysis to map thematic phenomena.

**Measure 13 — Release products on change and territorial evolvability.**
Study releasing externally the products built for IGN’s needs, e.g. evolution/evolvability products based on topographic vector databases, high-frequency medium-resolution land cover, or historical orthoimagery and DSMs to build **long, semantically labelled change series back to the 1950s**.
**Measure 14 — Use change detection as the basis for thematic datasets or services.**
Temporal services such as coastline erosion, land artificialisation (soil sealing) or forest health. Priorities are to be set with external sponsors. Long term, simulation and prediction will be studied in other projects, such as the Digital Twin of France and its Territories.
### F. Cross-cutting: governance and coordination
**Measure 15 — Coordinate and animate internally and externally.**
Roadmap governance will coordinate internally to pool efforts and share information, good practice and skills. Changes to production chains will be accompanied by involving and valuing production technicians’ roles (checking, quality monitoring, creating training or evaluation data). External communication: events with public and private actors, and publication of progress.
**Measure 16 — Set up a benchmark framework to evaluate internal and external solutions.**
A lasting evaluation framework suited to IGN’s use cases and datasets, with associated evaluation datasets, in order to:
- build methods robust across the whole national territory;
- quantitatively measure the impact of internal models on production;
- evaluate solutions from external partners;
- compare methods to balance results against computing cost.

**Measure 17 — Continue and strengthen research, aiming at technology transfer.**
Main challenge: automatic methods to **update IGN’s vector databases** using mixed and VHR acquisitions, plus **3D** and text data. This requires training datasets and machine-learning models on various themes, and academic and R&D collaborations with French public and industrial actors. IGN could become a leading European actor in building benchmarks for updating national reference datasets.
**Measure 18 — Rely on scientific partners to broaden the technologies used.**
On some topics (text processing, InSAR, active learning), IGN will rely on partners, e.g. through **PhDs or co-funded research projects**.
**Measure 19 — Work with industrial partners to scale up.**
Industry is starting to offer change detection, often based on medium-resolution satellite imagery for land-cover change. IGN will assess what these new services bring for its own needs, and whether private actors can provide services that need scaling up for its updating or thematic production.
**Measure 20 — Plan human resources and develop skills.**
Given the breadth of the topic, staffing needs are varied and involve many IGN departments. Some actions are already counted in new products or datasets; others will be part of modernising production chains.

---
## Glossary of key French terms

| French | English |
| --- | --- |
| référentiel | reference dataset |
| détection de changements | change detection |
| mise à jour | update |
| millésime | vintage (dated edition of a dataset) |
| différentiel | differential / diff between editions |
| signalement | change report / alert |
| investigation | exhaustive review of an area for changes |
| évolutivité | evolvability (how much / how fast an area changes) |
| appariement | (data) matching |
| THRS (très haute résolution spatiale) | VHR, very high resolution |
| MNS (modèle numérique de surface) | DSM, digital surface model |
| orthovraie | true orthophoto |
| numérisation automatique | automatic digitisation |
| chaîne de production | production chain / pipeline |
| Jumeau Numérique de la France et de ses Territoires | Digital Twin of France and its Territories |