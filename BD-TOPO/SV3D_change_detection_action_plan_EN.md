---
notion-id: 22b4d8a9-b221-82a6-abeb-013525c08d8d
---
# CHANGE DETECTION — Objectives and Action Plan for the SV3D, 2024–2025
*English translation of the IGN document “Détection du changement – Objectifs et plan d’action pour le SV3D – 2024-2025”, dated 5/12/2024 (31 pages). Figures are described in italics; acronyms are kept as in the original, with a glossary at the end.*
*Written by: Floryne Roche — Reviewed by: Alexandre Leonardi — Approved by: Bertrand Pailhès, 5/12/2024*

---
## Change detection at the SV3D
Begun in 2023, the preparatory work for drafting an institute-wide technology roadmap on change detection led, at the end of 2023 / start of 2024, to an **“Interim report: scientific overview and assessment of needs”**. This work continued in 2024 with cross-directorate and cross-department reflection workshops, and is due to result, at the end of 2024, in the finalised technology roadmap of the institute.
Following on from these reflections, and ahead of the finalisation of the institute’s roadmap, this document presents, for the SV3D, contextual elements, objectives, and an operational breakdown of those objectives.
The proposed actions are intended to start without waiting for the institute’s roadmap to be finalised, and to be completed by the end of 2025 or readjusted. They prepare the changes that the institute’s roadmap will carry, while helping to break down the silos between the department’s different productions.

---
## Contents
1. Definitions
	- 1.1 Change and discrepancy
	- 1.2 Update and currency catch-up
	- 1.3 Specification catch-up and enrichment
	- 1.4 Summary
2. Some salient points about change detection
	- 2.1 Change detection: what for?
	- 2.2 Automatically detecting change: for what purpose?
	- 2.3 Evolution of the territory and modification of databases
	- 2.4 Change detection and discrepancy detection
	- 2.5 Loops
3. Objectives and stakes for the SV3D
	- 3.1 Knowing how to evaluate change detection
	- 3.2 Preparing the creation of a DCHAN product
	- 3.3 Preparing the pooling of a common change-detection building block
	- 3.4 Giving meaning to transformations
	- 3.5 Reducing irritants
	- 3.6 What will not be covered in this document
4. Operational breakdown
	- 4.1 Getting organised
	- 4.2 Describing the evolution of territories
	- 4.3 Producing “better”
	- 4.4 Making sure we are heading in the right direction

---
## 1. DEFINITIONS
At IGN, talking about change detection also means talking about evolution of the territory, evolution of databases or reference datasets, updating and upgrading — so many words for which there is no shared definition at IGN. Before going further, let us agree on their meaning.
### 1.1 Change and discrepancy
- **Change**

First of all, what is a *change*? The territory is constantly changing: trees grow, fields are mown, roads are built, buildings constructed, traffic directions modified, land artificialised, riverbeds altered, river flows vary, town-hall opening hours change… For some of the products and processes run at IGN, these changes require a specific action. For others, they don’t.
In our context, a change is a *modification¹ of the nominal terrain* — that is, *of the real terrain as seen through the specifications* of a *given product* — between *2 dates*. This modification may be physical, administrative or of another nature. The change corresponds to the attributes (geometry included) of the objects describing the territory in the reference dataset concerned becoming out of date, according to that dataset’s specifications.
- **Discrepancy (écart)**

During production processes, two reference datasets are sometimes compared, for example the BD Uni overlaid on an orthophoto or on LiDAR. *Discrepancies* between the two datasets can then be detected. This is not really change detection, but the observation of a discrepancy between two representations of the territory.
This discrepancy may or may not lead to a modification of one of the two datasets, depending on the dates of the data and their respective processes.
*Figure 1: Example of discrepancies between the 2023 BD Uni (in black, before integration of the restitution on the 2023 ortho) and the 2020 orthophoto (left) or the 2023 orthophoto (right). Donzère (Drôme, 26).*
¹ *For clarity, the term “modification” of the terrain is preferred to “evolution” of the terrain, since an “evolution” is a specific object in MAJEC.*
### 1.2 Update and currency catch-up
A change in the territory as defined above will logically lead to a modification of the reference dataset concerned, since change is defined with respect to the dataset’s specifications.
- **Update (mise à jour)**

An *update* is a modification of the database to take a *change* into account, i.e. the *appearance* or *disappearance* of an object (creation of a building in the BD Uni), the substantial *modification of a geometry* (extension of a wooded area) *or* the modification of *one of its attributes* (a street name) *of the nominal terrain*.
If we know that there has been a change in the territory — either from analysing a dataset at two different dates (e.g. analysis of 2 aerial photo campaigns (PVA) in the RPG), or from a partner reporting a modification, or from a discrepancy observed against a piece of data within the update periodicity of the process (e.g. construction of a roundabout announced in the minutes of a municipal council) — we will consider it an update.
- **Currency catch-up (rattrapage d’actualité)**

During production processes, two reference datasets are sometimes compared (for example the BD Uni and an orthophoto) and *discrepancies* between them detected. This is not really change detection, but the observation of a discrepancy between two representations of the territory. This discrepancy may lead to a modification of one of the two datasets, considered less up to date or too far from the nominal terrain and the quality specifications. We will then speak of *currency catch-up*.
Take the example of the BD Uni overlaid on the most recent orthophoto, where the representations differ, e.g. because a building visible on the ortho is missing from the BD Uni. With these two pieces of data alone, it is not possible — unless the previous orthophoto is used — to know whether the building corresponds to a change between the previous ortho vintage and the one being used, or whether it was missed during the previous investigation-restitution phase.
*Figure 2: Example of currency catch-up. Left: 2023 BD Topo before restitution, overlaid on the 2020 ortho. Right: BD Uni (in black) after integration of the 2023 restitution, overlaid on the 2023 ortho.*
It can also happen that analysing 2 datasets at different dates shows there was no change on the ground, but a discrepancy with another dataset is nonetheless observed. For example, a discrepancy may be found between the RPG and the most recent ortho without any change between the 2 photo vintages. The modification of the RPG will then also be called currency catch-up (in the RPG process, the term used is “*mise à niveau*”, upgrade).
- **Distinguishing update and currency catch-up**

Distinguishing a currency catch-up from an update is a matter of input data and of timing between datasets. The distinction is not a problem as long as we only want a dataset that is “up to date” at time T. But as soon as we want to track the evolution of the terrain over time from database modifications, or implement retroactivity (cf. RPG), the distinction becomes more critical.
Note that the presence in databases of old currency catch-ups, indistinguishable from updates (or from recent currency catch-ups), makes it complex to derive a meaningful territorial-evolution product. This is only possible if the rate of “catching up on omissions” is small enough, for users, compared with the rate of real modifications.
In this document, we propose to make the distinction between “update” and “currency catch-up” as far as possible, even though in practice — particularly in the BD Uni process — the two are often conflated.
### 1.3 Specification catch-up and enrichment
While a change in the *nominal terrain* always — by definition — induces a modification of the dataset, a modification of the dataset does not always induce a change. This paragraph points out several cases where a modification is made to a dataset because of an action on its specifications, and not because of a modification of the territory.
- **Specification catch-up (rattrapage de spécification)**

As opposed to an update, a *specification catch-up*, called *mise à niveau* (upgrade) in several processes², is a *modification of a dataset* to correct a wrong representation or *to modify or improve the representation of an object*, without there necessarily being a modification (creation/deletion) of that object on the ground. Several cases coexist:
- **A check of the specifications.** A check may reveal non-compliance with the specifications.
	- In the BD Uni, for example, swimming pools near campsites must not be captured as a water body of type reservoir-basin but as a sports ground of type swimming pool. Discovering this error will lead to a BD Uni upgrade: MAJEC collectors are asked to check their area. The object has not changed in nature, but its record in the database may be modified.
	- In the RPG, “upgrade” is also used when an object’s geometry is realigned on the orthophoto. The positioning is modified, but the object’s existence and nature are not called into question.

*Figure 3: Example of geometric specification catch-up (or geometric upgrade). Left: 2020 BD Ortho and 2023 BD Uni before integration of the restitution; right: 2023 BD Ortho and BD Uni after the 2023 restitution.*
- **A change of specification, inducing changes to objects.**
	- In the RPG, hedges adjoining a forest, which could previously be classified either as hedges or as forest, eventually had to be considered as forest. Some “hedges” therefore became “forest” (the database is modified, the object’s class changes) without the terrain having changed. In the RPG, this is called an upgrade.
	- In the BD Uni, the move to BD Uni v2 brought many changes of this type.
- **An added constraint on the specifications, inducing attribute changes.**
	- In the BD Uni, centralised upgrades can be carried out by TAC: for example, the decision was made to assign administrative ZAIs an importance defined by their nature. This specification, not explicit at the time of initial capture, is applied a posteriori. This leads to a database modification with no change on the ground.

² *For the BD Uni process, “mise à niveau” (upgrade) is systematically a specification catch-up. What is called “mise à niveau” in the RPG, on the other hand, can be either a currency catch-up or a specification catch-up.*
- **Enrichment (enrichissement)**

Finally, a dataset is sometimes *enriched*. Comparing a dataset with a partner dataset can lead to enriching the dataset maintained by IGN when the specifications evolve (for example, adding DFCI tracks, which are added to the specifications). IGN can also choose to capture new objects, such as car parks or parks and gardens. This database modification does not necessarily correspond to a modification of the nominal terrain: the paths, car parks or parks have not necessarily appeared recently on the ground.
> *Note: in the BD Uni, updates, upgrades and enrichments have theoretically been distinguishable since 2017, via an attribute carried by the reconciliation zone. Currency catch-ups, however, are conflated with updates. Since all these modifications are mixed together, it is currently not possible to obtain the state of the terrain at a given date T.*

### 1.4 Summary
The distinction between these terms comes up again and again in discussions. This document will aim to use each of them as well as possible.
The following diagram summarises the terms. T0 and T1 are defined as two currency dates of “the other dataset” — typically two aerial photo dates — against which a vector dataset is compared, whose date may be vintage-based (the RPG) or not (the BD Uni, updated continuously).
*Diagram (page 10), rendered as text:*
**A reference dataset is modified because of:**
- **Modification of the specifications**, which can be:
	- addition of data not maintained by IGN → **enrichment**
	- addition of new objects → **enrichment**
	- addition of constraints on the specifications → **specification catch-up** (*mise à niveau* in the RPG and the BD Uni)
	- modification of specification → **specification catch-up**
- **Check of the specifications** → **specification catch-up**
- **Discrepancy observed with another dataset**, where:
	- we know there have been recent modifications of the territory (change between T0 and T1 corresponding to the update periodicity) → **update**
	- we know there has been no recent modification of the territory (no change between T0 and T1) → **currency catch-up** (called *mise à niveau* for the RPG)
	- we don’t know whether there have been recent modifications of the territory (no information on T0) → **currency catch-up**

---
## 2. SOME SALIENT POINTS ABOUT CHANGE DETECTION
### 2.1 Change detection: what for?
The 7 workshops organised for drafting the institute’s change-detection roadmap showed that change detection touches several different stages of the production chains.
**Downstream, as a final product**
IGN has long been a “photographer” of the territory at a moment T. Today, IGN teams are asked to be able to bring out the phenomena explaining the state of the territory, and therefore to show where the territory has evolved over a given period, in order to draw diachronic analyses from it.
The location and nature of territorial changes can therefore be considered a product in itself, whose specifications remain to be built. This product can come from multiple sources (DSM differential, change-detection algorithm on images or LiDAR point clouds, database differentials between two instants T0 and T1), and be designed in multiple ways (given frequency, configurable, type of attributes considered, on-the-fly computation…).
**In the middle, to guide the update**
For years, BD Uni updates within MAJEC have been guided by knowledge of areas where the geometric and physical description of the national territory’s surface is potentially out of date. This knowledge comes not only from the investigation phase on orthophotos every 3 years, but also from many other sources that contribute to the MAJEC operator’s ongoing knowledge of the territory. These sources include document monitoring, partner data, the open-data context, collaborative reports…
The RPG update process also relies on change detection to guide the areas to update.
Within IGN, the automatic computation of intermediate or final data from images (OCS heat map, DSM differentials) yields new data sources that may be further indicators of territorial modification. These help guide updates or currency catch-ups of the vector datasets.
**Upstream, as a trigger for updates**
In addition to systematic acquisitions, knowledge of the evolution (or evolvability) of territories has the potential to help target areas to acquire or process as a priority, in particular for airborne or satellite acquisitions, which are the basis of currency catch-ups for the databases.
**Change detection: multiple uses and sources**
“Change detection” therefore cannot be defined as a single step in a linear process based on one type of data. The sources of change detection are multiple and complementary. They are involved in what is really a continuous cycle of observation of the territory.
- We sense that one (or several) “change detection” product(s) will meet needs.
- Aerial or satellite acquisitions, and in the longer term LiDAR or radar, can feed database updates.
- Textual information (document monitoring) and vector information (collaborative) also feed the databases.
- It is this information (information about the change, or the actual modification in the database) that can feed the prioritisation of future acquisitions.

*Figure 4: Position of change detection (purple) in vector and image database production. The cycle runs: acquisition planning → aerial or satellite images → change detection on images → update and catch-ups of the database (also fed by document monitoring, partner data, collaborative reports, open data…) → historised vector database → change detection on the vector database → back to acquisition planning. “Change detection products” are fed from these steps. Dotted links are not yet operational.*
Neither solely upstream nor solely downstream, change detection must find its place at several levels, and in how they fit together.
### 2.2 Automatically detecting change: for what purpose?
The previous paragraph showed that change detection can sit at several levels in IGN’s production chains: as a final product, as a starting point, or as an intermediate guide. In fact, change has been detected at IGN for years: prioritising acquisitions over natural-disaster areas, guiding BD Uni updates with change information, or providing BD Topo differentials to our users.
What we want to develop is the *systematic* use of *automatic* change detection³. For what purpose?
Discussions within the drafting group of the institute’s change-detection roadmap brought out several objectives:
- *Optimising acquisition capacity*, to prioritise certain acquisitions in the service of public policy where most useful.
- *Gains in time and frequency*: with a view to better monitoring of the territory, we are asked to observe it continuously⁴. One avenue is to produce more often and therefore — with constant resources — faster, while reducing the time between observing a change and integrating it into the database.
- *Gains in quality*: it would be easy to produce faster by producing less well, for example by lowering the completeness requirement. But we want to maintain or even improve data quality.

It is through these criteria (prioritisation, time and quality gains) that the usefulness of the envisaged changes will be measured, not only from the department’s point of view but also at the institute level.
It is important to note that while automatic change detection *can* meet these objectives, it is not the only means. At times this document will also mention points that may seem remote from change detection, but which nonetheless address, in another way, the objectives targeted by automatic detection of change or non-change.
³ *This action plan will mainly address the automatic part of change detection that can be pooled between chains. Less focus will be placed on the manual part of processing change detection, which is the responsibility of each chain.*
⁴ *Note: considering that better monitoring of the territory means continuous observation rather than finer observation, or more fieldwork, is a working assumption set by the directors.*
### 2.3 Evolution of the territory and modification of databases
The first part, on definitions, showed that there is no one-to-one correspondence (bijection) between database modification and terrain evolution. This raises issues for the use of modifications recorded in databases.
**The difficulty of automatically producing a change-detection product from vector data**
During the workshops for writing the institute’s “Change detection” roadmap, the difficulty of distinguishing updates from upgrades⁵ in the databases was raised several times.
If we consider — as is the case in the BD Uni, though not immediately — that a distinction is possible between what relates to actions on the specifications and what relates to modifications of the objects themselves on the ground, the issue of currency catch-up remains, which to date is not differentiated from updates.
As mentioned in 1.2, the difficulty of differentiating “update” from “old currency catch-up” in vector databases makes it complex to derive a meaningful territorial-evolution product. This is only possible if the rate of “catching up on omissions” is small enough, for users, compared with the rate of real modifications.
This problem disappears when dealing with vintage-based image or LiDAR territorial-observation data.
**The difficulty of automatically annotating training data**
In the current state of the art, AI change-detection models need to be trained on annotated data. Currently, for all the reasons given in the first part, it is not possible to reliably derive annotation data for change or non-change detection automatically and directly from the BD Uni; it is conceivable only for certain objects and with certain reservations.
It can nonetheless be used for pre-annotation, for targeting areas of interest, or for estimating the distribution of annotations.
⁵ *At the time of the workshops, the term “mise à niveau” (upgrade) covered, depending on who was speaking, currency catch-ups, specification catch-ups, or both.*
### 2.4 Change detection and discrepancy detection
Change detection between 2 vintages of the same dataset is, in the current state of the chains, used in building the different vintages of the OCSGE, in the RPG, and in partnerships with local authorities or national bodies (DGFiP). In the other products, the work is rather on discrepancy detection.
Today, databases (RPG, BD Uni) are compared with CoSIA to detect discrepancies that should lead to a currency catch-up of the database. Although we speak of change detection by default, since detection here happens between two different datasets, it is rather detection of discrepancies between two datasets that are both supposed to correspond to the nominal terrain at the time they were built.
In reality, change detection between 2 vintages is only used in part of the processes, the rest using discrepancy detection.
### 2.5 Loops
**Feedback loop: the question of corrections**
Today, and even more directly tomorrow with the INCA project, cartography will be derived from the BD Uni. However, modifications made by cartography are not sent back to the BD Uni. So there are modifications of the territory (e.g. boundaries of vegetation zones) detected and corrected in a downstream product but not passed back to the source product. In other words, for lack of a feedback loop, this territorial evolution (this currency catch-up) is not taken into account in IGN’s main vector database.
The situation is similar for LiDAR, the OCSGE (which relies on the BD Uni) or the ortho (which relies on DTMs): to date, corrections made to these products, whose processes partly rely on other products, do not seek to pass the corrections reported by users back upstream of the product itself, to the products used to build it.
At most, product teams analyse an automatic product (classification for LiDAR, CoSIA) that relies on their product, to see what can be drawn from it. Teams take care not to enter a sterile loop (for example, the automatic LiDAR process only looks for wind turbines where the BD Uni has them: so there’s no point trying to feed BD Uni wind turbines from automatic LiDAR).
What link can be made between the different products, and what forwarding of user feedback to the products used as inputs in the process? (For example, wind turbines detected *by users* in the LiDAR point cloud could be sent back to the BD Uni.)
If the aim of implementing automatic detection of change and non-change in production chains is a time gain (at better or equal quality), in particular with the goal of not processing the same changes twice, then there are other areas of action and de-siloing to address than automating processes.
**The particular case of AI**
A point of attention on model drift related to possible closed loops: we want to generalise automatic capture through AI as much as possible. But a model must be regularly retrained, or at least fine-tuned on a few areas, to ensure its performance persists. To what extent is it likely to drift if it is eventually trained on annotations themselves generated by the previous AI model? Or if the input data change slightly (express orthos, true orthos)? This point should be kept in mind.

---
## 3. OBJECTIVES AND STAKES FOR THE SV3D
Discussions with the directors show that the 2 main objectives to address are:
- **Progressing towards automation of all themes**, for a potential time gain. The aim is to redeploy operators to higher-value tasks, leaving automatable tasks to the computer. One avenue is to work on a common change-detection building block.
- **Producing and releasing a product showing the dynamics of territories**, whose specifications remain to be built.

This part breaks these objectives down into stakes for the SV3D, considering change detection both as a *means of production* and as a *product to be derived* from our databases. The next part proposes an operational breakdown of these objectives and stakes.
### 3.1 Knowing how to evaluate change detection
Today, neither the SV3D nor IGN has an identified tool or method for evaluating changes to our processes or contributions from industry.
Since there can be no question of changing our processes and production chains merely for the sake of changing them or adding AI, we need a method, and where applicable data, allowing us to:
- easily evaluate what a modification of the change-detection method brings to our processes;
- easily evaluate what detection methods proposed by industry or partners bring to our processes.

> The choice is made here to exclude a “generic” evaluation of a change-detection method (or comparison of methods). For the department, an evaluation only makes sense for a given objective, i.e. within a specific process or a specified product, by measuring fitness to specifications.
> This implies defining, for each process, the objective of change detection within that process.

### 3.2 Preparing the creation of a DCHAN product
To date, not all of our vector databases can differentiate updates, currency catch-ups, specification catch-ups and enrichment.
It is therefore useful to analyse the possibility of evolving our databases and processes to differentiate these four kinds of evolution. If done, this differentiation would (cf. 2.3):
- prepare the release of a product describing territorial evolution derived from the databases;
- make it easier to build training data for AI change-detection models.

### 3.3 Preparing the pooling of a common change-detection building block
**Making change detection a structuring line of work**
The working hypothesis is the following: at the heart of the database production and update processes is a change-detection step. This step is central, identifiable and isolatable, poolable, and is the focal point on which to act to improve database quality, update frequency, etc. Since it is common to several processes, treating it transversally would lead to a pooling of resources benefiting all processes.
At first, this hypothesis must be studied and discussed, by making change detection a structuring line of work for process evolution. If the hypothesis is confirmed, the work done to verify it will provide a solid basis for transforming the processes in this way and achieving the expected results, while reinforcing change detection as a structuring line for the department’s and IGN’s work.
**Not constraining work at process level**
Initiatives are already under way, chain by chain, to analyse what one or another “source” data from automatic change detection (CoSIA, or the RPG modernisation) brings to the different processes.
These initiatives should continue for each production chain, taking into account both the expertise of the product team producing the data (which knows its limits) and that of the product team using it (better placed to see its possible uses), focusing them on change detection, anticipating the pooling of sources, and taking evaluation questions into account (cf. 3.1).
**Making sure useful sources are available in the right form**
- *Aggregating existing useful sources*

Many usable data sources are available for the processing chains. But most operators are already saturated with information. How do we make sure that:
- they have the useful data;
- they have *only* the useful data;
- the data reach them aggregated (the partner’s report, the info in the local authority’s minutes, the BOAMP info, the report on the orthophoto, the differential with partner data, …)?

It is essential to think about how to present change-detection data to the operator so that they are usable.
- *Specifying the production and provision of “sources”*

Consider two situations:
- Recently, a DSM differential with the previous ortho vintage’s DSM has been produced systematically from the correlation DSMs obtained after aerial photo campaigns. As it stands, this raw product is too noisy to be used directly.
- The heritage archiving agreement for the heat maps from AI predictions for the OCSGE is being finalised. These data, actually used for the OCSGE, are not those produced on express orthos (used for the RPG or the BD Uni), and come from a variety of models (between departments or vintages).

It is observed that a number of data — intermediate like the heat map or derived like the DSM differential — are usable, or could be, to feed the institute’s processes.
There is a stake in making these data more accessible, and for the SV3D as a user in being a stakeholder in specifying these source data, any processing, the trigger for their computation, and their archiving.
### 3.4 Giving meaning to transformations
IGN, and the SV3D in particular, has a group of staff experienced in their fields, with complementary and rich perspectives thanks to the variety of positions held, themes covered, careers and daily contacts.
Two observations follow:
- Staff who handle the data daily are competent to have a relevant opinion on how to produce it. Their input should be taken into account.
- Changes that may affect operating procedures and ways of working must be understood to obtain team buy-in, limit resistance and so make work more efficient.

This will notably facilitate early buy-in to projects.
In parallel, governance of these topics must make actors accountable by involving them in defining the problems (do we agree this problem should be investigated?), choosing solutions (which is most suitable?) and their evolution/maintenance.
> To this end, it will be useful to enable understanding and ownership of the usefulness of these changes, to communicate about their impacts, and so give meaning to these transformations. It will notably be useful to co-construct with the various actors from the innovation phase onwards.

### 3.5 Reducing irritants
Producing quickly and better in an optimised way requires the means and resources to do so. This concerns data, (operational) tools, human resources, instructions, ergonomics, buy-in, understanding, the meaning of work, communication…
So many topics likely to be discouraging and demotivating irritants for the various actors. Even a process that works well during a test phase, if poorly perceived by operators, poorly understood, or poorly scaled up, has every chance of bringing no gain at all.
> We propose to consider that producing quickly, better, with good quality and in an optimised way is not only a technical matter, but also a matter of listening, in order to detect and address irritants.

### 3.6 What will not be covered in this document
This document deals with the action plan *for the SV3D* on change detection. Some actions do not seem to fall under the SV3D’s remit, but will have an impact and must therefore be addressed. They will probably be mentioned in the institute’s roadmap. Others will be addressed and detailed later.
- **The specification of the change-detection product(s)** will not be covered here. In product mode, the questions will be what we concretely want to do, and for whom.
- **Should the products we aim to produce using automatic change detection have their specifications revised**, to fit both partners’ real needs and our capacity to meet them? Pooling, automating, increasing added value are notions involving need, fitness to need, quality (and possible over-quality), currency. What balance between interest, needs, production capacity, resources and funding? These questions will need to be asked as things evolve, and in the work carried out under BD France, so that production teams can propose several types of products and quality levels, allowing an informed choice.
- **Relying on partner data** is only possible if partners professionalise the maintenance of their data (specifications, persistent identifiers, quality information, …). This requires time-consuming lobbying of partners by the DATACs and the DP. Such lobbying is made easier by the existence of a consensual nominal terrain — hence a standard, hence participation in national bodies such as the CNIG — and therefore human resources for this.
- Similarly, **IGN’s participation in geo-commons** such as the RNB or the BAN helps, by participating, to understand them, feed them and be able to use them.
- **Resources are also needed to respond to calls for commons** from other projects, so that technical experts can spend time in the state data sphere.

---
## 4. OPERATIONAL BREAKDOWN
This part proposes an operational breakdown of the stakes and objectives for the SV3D, with a 2025 horizon. The proposed actions are intended to be completed or readjusted, and in all cases evaluated, by the end of 2025.
### 4.1 Getting organised
**Democratising change detection at the SV3D and in the Directorate of Data, Maps, Forest and Territories**
- *Existing bodies for sharing on other topics*
- **The AI network at the SV3D (+ SIS and IF):** this network enables relevant and enriching exchanges on operational topics involving AI. However, everyone works individually on their own topic. Since the SV3D actors working on change detection are the same, the relevance of a second network is questionable, unless agents are regularly brought together in person to decide on a direction. But this is close to the idea of a cross-functional team.
- **The LiDAR HD valorisation network:** a network for sharing uses of a specified dataset, already produced over a large part of the territory, which is not the case for change detection, a less mature and more cross-cutting topic. Through well-prepared presentations, the network’s exchanges help understand the uses of the data, at the SV3D and elsewhere, in connection with those who designed its production process, who can warn of possible misuse.
- **The géopitch:** a weekly slot, initially designed for the “professional market” sphere but open to all IGN staff. Géopitches present the state of play on a given topic. They let interested staff keep informed of what’s being done at IGN. It’s also a chance to ask questions and propose good ideas — sometimes too late (internship-topic ideas) for lack of being informed earlier.
- **The AI agora:** besides its dedicated Teams team where internal and external news is regularly posted, the AI agora regularly (theoretically every 15 days) gathers interested staff for a presentation on a particular AI-related topic, with internal or external speakers.
- **Internal meetings:** with frequency and content varying by unit, team meetings are also places where information is passed on.
- *Democratising change detection*

Change detection concerns, closely or remotely, a large number of staff. Not all are interested in understanding its stakes (uses, techniques, organisation, …), but several want to understand what is being built, contribute their questions or ideas, and understand how what they do daily makes sense downstream, especially outside IGN.
⇒ Set up, as soon as possible, a recurring exchange slot open to all on change detection. It would cover 3 types of topics:
- upcoming topics: a chance to collect ideas, points of attention, possible expressions of interest;
- ongoing topics: progress updates, presentation of results;
- downstream topics: what is done elsewhere with what we have set up at IGN.

As the main user of change detection (by number of teams and staff involved), the SV3D is legitimate to initiate this exchange slot.
In parallel, every staff member would be offered monitoring time (“veille”), giving them the ability to explore topics they find useful or interesting. This time, limited to encourage targeting, would be materialised by a specific time-booking code and the corresponding provisioned hours.
⇒ Materialise with a specific time-booking code the offer of monitoring time to each staff member.
**Running a “free-ranging” and variable cross-functional team on change detection**
Although forming a dedicated, permanent cross-functional team on change detection was initially ruled out, the following points must be considered:
- The goal of pooling a change-detection building block across processes argues for treating change detection as a topic in its own right, and not as a technical or thematic skill (like AI or database administration) for which an information-sharing and good-practice network would suffice.
- The product method suggests that for any new product, a multidisciplinary, autonomous team is formed, fully dedicated to the topic, so as not to have to constantly arbitrate. Experience shows that when you devote a percentage of your time to “another topic”, it is regularly deprioritised. Moreover, the team’s multidisciplinarity allows better handling of the topic.
- At the SV3D, as at the SVRP and in DT (but also at the SIS, SIA, …), there are staff competent in their topics who master them (production chains, stakes, difficulties of change detection). Hoping to gather these skills and knowledge in a small team of a few people is illusory. It is much more effective to go and find skills where they are.
- One of the stakes in evolving production chains is giving meaning to the transformations. And who better than the product or production-chain team members to know, understand and therefore pass on the changes?

It is therefore proposed to reverse the paradigm “a staff member devotes xx% of their time to change detection while remaining in their team”, transforming it as follows:
- Interested and relevant staff are temporarily (a few weeks to months) seconded to a cross-functional change-detection team. The time spent in this team is limited: this allows internal transmission to the directorate and department to be planned from the start of the work.
- During this secondment, their time is mainly (>75%) devoted to change detection, the rest allowing them to handle urgent matters from their home team. Action prioritisation is thus reversed compared with a classic arrangement.
- This (planned) secondment lets the staff member anticipate the transfer of skills to another team member while remaining in support, and lets the unit head formally acknowledge a resource’s reduced availability. It would ideally be recognised from an HR point of view.
- The secondment ideally involves a physical change of office, to be closer to the other team members but above all to step away from day-to-day matters.
- It is called a *free-ranging* (“buissonnante”) team because these “secondments” are not meant to happen all at once. Team size and composition therefore vary over time.
- At the end of the secondment, the staff member returns to their home team with what they have seen, understood, implemented, … thereby facilitating the pooling of change detection and its application.

One to two people are permanently assigned to this team to follow topics end to end and hold long-term knowledge of the various pieces of work, including a coordinator who will lead the team and its work and be the referent at DDC level.
This “free-ranging” cross-functional team arrangement, relevant for initiating the work, is to be re-evaluated regularly to judge whether to turn it into a product team.
- *Link with other directorates*

As seen in the first part, change detection is not limited to one of the 2 future directorates resulting from the DOT. The link with the Earth Observation and Positioning directorate must be ensured. It will be ensured by two dedicated referent posts (one per directorate) to steer the work and, beyond that, implement and bring the roadmap to life. Initially, it may be relevant to involve DOP staff in the cross-functional team.
Coordination at institute level will be done through the steering of the institute’s roadmap, set at that level.
**Identifying the actors**
Many people at IGN are involved in change detection, which can make it hard to find a contact or information on a particular topic.
⇒ Propose a map of actors and topics covered, which will help supply speakers for the change-detection pitches.
### 4.2 Describing the evolution of territories
**Strengthening the ability to distinguish update, currency catch-up, specification catch-up and enrichment in the BD Uni**
- *Processes, tools & database*

In the BD Uni, updates, upgrades and enrichments are currently distinguished through the reconciliation zones. Note however that:
- the distinction between upgrade, update and enrichment is not systematically made by operators (use of “omission zones”) for reasons of practicality and process ergonomics;
- this information is filled in manually by operators. Given that the terms had to be defined at the start of this document, one may question whether their understanding is shared;
- the distinction between currency catch-up and update cannot be made without data and extra workload.

Being able to make such distinctions will probably require changes to the process (how and what to do), the tools (Géoconcept) and the databases (the BD Uni itself).
⇒ Evaluate the relevance of distinguishing, for a territorial-evolution product (linked to its specifications, currently undefined), between update and currency catch-up (the question of relative percentages).
⇒ If appropriate, evolve the process, tools and database to be able to automatically differentiate updates from currency catch-ups. In particular, evaluate the possibility of automatically filling in the “appearance on the ground” attribute, in line with user needs carried by the DP.
⇒ Question the process ergonomics and time needed to make it easier to distinguish update, currency catch-up, specification catch-up and enrichment, and if appropriate strengthen communication about its usefulness.
Moreover, the distinction between update/currency catch-up, upgrade and enrichment is not passed on in the BD Topo product, which makes database differentials between 2 dates unreliable for tracking territorial modifications. Should the BD Topo specifications evolve to allow this use?
⇒ Support the DP, or even take the initiative if the topic isn’t being carried, in any choices to evolve the process deriving the BD Topo from the BD Uni.
> *Note: it will be worth asking SDISs and DDTs what they lacked when using the BD Topo for diachronic analyses, as well as internal teams (OCSGE, TAC); knowing the reuses made by more distant actors (researchers in particular) would also be relevant, e.g. through ENSG.*

- *Anticipating the move to BD France*

The arrival of BD France may reshuffle the cards; it is important to consider this from the start of the BD France project, and to limit changes to the BD Uni if a change is coming soon.
**Evolving processes to be able to recover useful data**
The BD Uni was covered in the previous paragraph. While it is IGN’s central vector database, other databases or processes exist, linked to public policies, that require sweeping the territory. Today, it is not possible to derive useful data from these products or processes to feed AI models or validate processes, because there is no distinction between currency catch-up, specification catch-up and update.
⇒ Analyse the various processes handled at IGN to evaluate the relevance of modifying them to obtain useful data for change detection.
Some examples:
- **RPG.** Phase 1 cannot be used for change-detection needs, because of the imprecise positioning of reports, or their single nature when several would be needed. Are we able to evolve these specifications? Since Oukilé is maintained by IGN, what room for manoeuvre is there to evolve capture specifications without increasing workload, so the output data can be used for our own needs?
- **Cartography:** forest edges, for example, were modified by the SVRP without being sent back to the BD Uni. Can this information be used? Is using the collaborative space (espace Co) to transmit it viable? Should the source product be the BD Uni? The BD Forêt? This topic will be handled in connection with BD France.

### 4.3 Producing “better”
**Continuing the process-by-process initiatives for automatic detection**
- *By chain and by theme*

Initiatives are under way, chain by chain, to evaluate what certain sources can bring: OCSGE heat map, LiDAR, partner vector data…
Staff use external data to update IGN-maintained datasets:
- either when a data-exchange routine has been set up (ministries, Eurométropole de Strasbourg, Métropole du Grand Lyon, ACIDs…) through change detection within the source — an important first step. This method is not widespread because implementation is sometimes long, being complex for the partner (persistent identifiers, written specifications, quality requirements, …) and dependent on the partner’s availability and perceived interest;
- or through discrepancy detection between the database to update and the source data.

With a “change detection” vision, the aim is both to:
⇒ Continue studying these sources enabling discrepancy detection for currency catch-up: detection of change (or non-change) between the source and the database to produce (chain by chain, theme by theme).
⇒ Continue working on the move to change detection by differential between 2 vintages. For partner vector data, this entails an initial cost of data evaluation, attribute alignment, matching and enrichment where needed.
Combining these two points will make it possible to pool processing of the source data as soon as possible, instead of it being processed once per chain.
- *Anticipating pooling*

From this stage, good communication is essential to start defining the specifications of change detection between 2 vintages of a source.
⇒ Set up communication channels between the different teams using a change differential from the same data source.
⇒ Take part in specifying (frequency, presentation, possible pre-processing of the data) this change differential.
⇒ Evaluate the relevance of storing the produced data and their differential, given access needs and the ecological footprint of AI models if inference must be rerun regularly on the same area for the same data.
⇒ Ensure, where appropriate, the centralisation and archiving of the produced data and their differential.
**A tool for sharing change between products**
The first two points of 4.2 showed how to evolve existing processes so they can produce relevant and usable change information.
The aim now is to look not only at how to share this information from database modifications between processes, but also how to share the information used to make the database modifications (document monitoring, alerts, reports, investigations, DSM differentials…), for use in new processing chains where relevant.
To address this — which could be a centralisation tool (e.g. a database) or a set of decentralised mechanisms enabling change sharing — we will take inspiration from product mode, through the following steps.
- *Hypothesis to verify*

The hypothesis is that some actions, notably change or discrepancy analysis, are duplicated between chains: “the same work is done more than once”.
⇒ Analyse this hypothesis to confirm or refute it, backing it with figures.
⇒ Identify the objectives, and therefore the actions to implement, so the work is done only once (specification, communication, pooling, organisation …).
- *A minimum viable product, manual and local*

Before specifying a database, we need to know which data are really useful and therefore poolable for sharing. The best contacts for this will initially be the producers of other datasets themselves, those who actually use this information.
We propose forming a working group of various internal actors representing the variety of methods (MAJEC, readers, OCS, …), to share what they do to update the databases and the data they use.
In parallel, one or several limited geographic areas will be chosen (municipalities, for example). The different sources useful to these actors, and anticipated future sources (DSM differentials, OCSGE, OSM alerts, optical and radar satellite imagery…), will then be gathered “by hand” (Excel files, shapefiles, in a shared folder). Each working-group member can then explore the data to judge their relevance for their own work.
⇒ Define the elements common to several processes that could help improve (time spent, quality, fewer irritants) database update work.
> *Note: the point detailed in 4.4, “evaluation method for change detection”, will be needed to objectively assess the real gain.*

- *Manual provision*

The next step is to make this information available internally, still “manually” (flat files, on demand, possibly for a few areas only), to analyse actual use.
⇒ Offer “manual” provision of the useful data.
⇒ Analyse the actual use of these data and their relevance (did you consult this data, how often, in which cases, … did it bring you a gain in time, ergonomics, … ?).
- *Release*

Once the relevance of some data is proven, the most effective channel to release them can be considered. The aim is to move from “the operator goes and looks for useful information” to “it reaches them automatically”. We could start by analysing how the collaborative space could meet this need.
It will also be necessary to deal with the multiplicity of sources by aggregating the information. The grid and the split by theme need analysing. The form of the information — an already-analysed report, or the original source of the data (DSM differential) — must also be considered, gathering operators’ views.
⇒ Implement “automatic” provision of the data for the relevant processes, in a form suitable for the operator.
⇒ Address the multiplicity of sources, in particular their aggregation (with the IT department, DSI) and filtering (with the operators).
- *Automation*

Then, analyse whether some elements can be integrated directly into the database, automatically.
⇒ Determine the cases where a direct impact on the database is conceivable, consider the consequences, and evaluate the gain and risks.
**Suitable tools**
- *Document monitoring*

Document monitoring today represents several tens of thousands of hours of MAJEC operators’ work. During the “Change detection in free text” workshop held for the institute’s roadmap, several recommendations were made to gain productivity on this document-monitoring step.
⇒ Support the DSI in the work on change detection in free text.
- *Having operational tools*

If operators are asked what they need to do their work efficiently, the first answer remains “tools that work”.
Examples include: buttons that don’t do what’s expected, the 18 clicks to switch to infrared when annotating RPG phase 1 data, Géoconcept databases getting heavier as BD Uni enrichments accumulate and causing irritating latency, the 3 days needed for each archiving to retrieve the database according to the operator’s settings, the 40 classes on the TraiNminaTor capture interface…
AI and innovation are sometimes seen as “thieves” of development resources, not necessarily bringing improvements, raising fears for jobs, and preventing day-to-day irritants from being dealt with.
It is necessary to collect production irritants, or ergonomic improvement ideas, and devote resources to understanding and addressing them.
**Feedback loops**
As mentioned in 2.5, processes using a source dataset don’t necessarily report errors found in it back upstream. Yet this is a way to improve data quality and rationalise actions.
⇒ Analyse the links between processes and source data. For each process, describe the feedback loop to the source data when an error is reported in the final product.
In particular, the collaborative space seems an ideal tool for a feedback loop to the BD Uni. Is it available in the working environments of the different products? Are their operators trained?
⇒ Ensure that tools or processes for reporting errors exist, are relevant, and that operators are trained in them.
### 4.4 Making sure we are heading in the right direction
As mentioned in 3.1, we need a method and data allowing us to check that process changes are going in the right direction.
**Change-detection evaluation methods**
- *Propose a guide for setting up a change-detection evaluation method.*

⇒ Based on the ISO 19157 standard, the practices of the DOT’s quality unit, and the continuation of the reflections begun in the benchmark workshop held for the institute’s “change detection” roadmap, propose a good-practice guide for evaluating a change-detection method. These methods must address a currently identified weakness in our ability to evaluate what a new automatic process brings (for example, the qualitative and quantitative contribution of AI alerts for BD Uni buildings).
- *Analyse, understand and define for each process what is expected of change detection.*

While methods producing “generic change detection” can be imagined, their relevance for a given process can only be evaluated within that process.
⇒ Define for each process what is expected from automatic detection of change (or non-change). Derive measurable criteria to analyse what a modification of the change-detection method brings to the process.
Where workload comes into play, it will be worth asking how to measure the efficiency gain and, where appropriate, about the proper use of cost accounting and the associated usage instructions (staff, managers). This is to track time gains over the long term, and not only for the immediate relevance of evolving the process.
- *Equip ourselves with methods and/or tools to evaluate the evolution of our processes, in particular when it involves AI.*

AI inferences are rarely the whole of a production process that includes AI. In building the OCSGE, as in the LiDAR classification process for example, AI inferences are one part of the process. When the model evolves, what interests us is not so much the improvement of the model’s output as the improvement of the process as a whole. It is therefore useful to be able to measure the consequences of this evolution.
⇒ Acquire automatic tools (and data, cf. next point) to measure the gain from evolving a building block of our processes (as was done for LiDAR HD with COCLICO).
Moreover, as with any IT system, systems including AI can fail. The particularity is that, in addition to classic difficulties, there are extra possible causes of failure (data drift, concept drift, …). It is useful to be able to monitor these possible failures.
⇒ Equip our AI-involving processes with monitoring, possibly backed by statistics, so we can react (retraining, model evolution) in case of drift without waiting for customer feedback.
**Change-detection evaluation datasets**
- *Purpose of the datasets*

Excluding the training of AI models, which will not be specifically covered here, two use cases currently require a change-detection dataset:
- providing an industrial company or a laboratory with data on which to test its processes, to evaluate what its algorithm brings to our production chains (excluding a mere “generic evaluation” of its algorithms);
- having an evaluation dataset on which to run our processes regularly, to evaluate what changes to them bring.

The first dataset could be an extract of the second.
⇒ In the short term, create a minimal evaluation dataset that can be passed to Datalliance, following the good practices below.
- *Specify the dataset*

Specifications were written for data annotation for the work under way on the RPG. Are these specifications comprehensive enough for the SV3D’s other products? Are there already other topics needing annotations (forest evolution, clear-cut detection, textual or vector information…)?
⇒ For each new use case of a change-detection dataset, ensure clear data specifications exist, tied to use cases:
- What type of change counts as a change / non-change? (cut, tree height, road surface, type of decree)
- What output? Vector footprints, raster binary masks, targeting or document summaries…
- What useful input data? Image, vector, text, …
- Include domain knowledge on the variety of data to represent (landscape, spatial variety, source type, …).

⇒ Ensure the link with the DSI to guarantee these datasets are not redundant, or the relevance of pooling with another dataset or starting from another one.
- *Labelling the data*

Annotations are under way for the RPG use case. Should an evaluation set be extracted for the specific RPG case, which then could no longer be used for training?
Another option would be to use the BD Uni or other databases to pre-label evaluation data and have operators validate the labelling, sorting out specification or currency catch-ups.
⇒ Define, depending on opportunities, the best way to label the evaluation data.
- *Packaging and releasing the data*

⇒ Derive the relevant labelling from the annotations (footprints, binary masks, …).
⇒ Package the data, notably the various associated useful sources (aerial or satellite images, BD Uni, DTM, LiDAR, text, …).
⇒ Evaluate the relevance of releasing this evaluation data (cf. FLAIR, PureForest, FRACTAL …), and/or where appropriate keep part of it private to evaluate external solutions (LiDAR classification evaluation set).
⇒ Identify one or more resource people to provide support for the data (especially if released externally).
- *Pooling the dataset*

At this stage, it seems very ambitious or even unrealistic to aim for a single over-specified dataset (with fine enough granularity to serve all processes). But having one dataset per process may seem excessive.
We propose to work step by step, product after product, while systematically raising the question of pooling with existing datasets or anticipated future ones.
In particular, we will consider:
- the possibility of creating a unified dataset by grouping classes;
- building a first dataset based on land cover (image interpretation), from which other datasets could be derived by grouping or by over-specifying the first level of annotations (e.g. crop type) on one or several classes, with suitable tools.

⇒ Systematically examine the possibility of pooling a new dataset with previous ones (cf. link with the DSI).

---
## Glossary of acronyms and key terms

| Term | Meaning |
| --- | --- |
| SV3D | IGN department (service) the plan is written for; responsible for vector / 3D reference data production |
| DCHAN | *Détection de changement* — change detection (here, the planned change product) |
| BD Uni | IGN’s unified production database |
| BD Topo | Topographic database released to users, derived from the BD Uni |
| BD France | Future IGN database project expected to succeed / reshape the BD Uni |
| MAJEC | *Mise à jour continue* — IGN’s continuous update process for the BD Uni (and its operators, “majeciens”) |
| RPG | *Registre parcellaire graphique* — agricultural parcel register |
| OCSGE / OCS | *Occupation du sol à grande échelle* — large-scale land cover database |
| CoSIA | AI-based land cover product used for discrepancy detection |
| MNS / MNT | DSM (digital surface model) / DTM (digital terrain model) |
| PVA | *Prise de vue aérienne* — aerial photo campaign |
| TAC | IGN team carrying out centralised database treatments |
| ZAI | *Zone d’activité ou d’intérêt* — activity or interest zone (BD Uni class) |
| DFCI | *Défense des forêts contre l’incendie* — forest fire-defence tracks |
| BOAMP | Official bulletin of public procurement notices |
| DGFiP | French tax administration |
| SDIS / DDT | Departmental fire and rescue services / departmental territorial directorates |
| DATAC | IGN regional data teams working with local partners |
| DP | IGN product directorate |
| DOT / DOP | Directorate of Territorial Operations / Directorate of Earth Observation and Positioning |
| DDC | Directorate of Data, Maps, Forest and Territories |
| DSI | IT department |
| SVRP, SIS, SIA, IF, DT | Other IGN departments/units |
| CNIG | National Council for Geographic Information |
| RNB / BAN | National Building Register / National Address Base |
| INCA | IGN project deriving cartography from the BD Uni |
| Oukilé, Géoconcept, TraiNminaTor | Capture/annotation tools used in production |
| COCLICO | Evaluation tool used for LiDAR HD classification |
| FLAIR, PureForest, FRACTAL | Public IGN AI datasets |
| Datalliance | Partner/consortium to which evaluation data may be passed |
| *Mise à jour* | update (real change on the ground) |
| *Rattrapage d’actualité* | currency catch-up (fixing an outdated/missed representation) |
| *Rattrapage de spécification* / *mise à niveau* | specification catch-up / upgrade |
| *Enrichissement* | enrichment (adding newly specified data) |
| *Écart* | discrepancy between two representations |
| *Terrain nominal* | nominal terrain (reality as seen through the specifications) |