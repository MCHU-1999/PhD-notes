---
notion-id: 41a4d8a9-b221-807d-9ae4-ff85247bb363
---
> [!tip] 💡
> Translated from the French originals in IGN’s internal magazine *Échanger*, issues 323 and 325. The two articles form a two-part series: the first asks what change detection covers, the second defines the vocabulary.

**Key terms (French → English)**

| French | English used here | Meaning |
| --- | --- | --- |
| terrain nominal | nominal ground | The real world as seen through a product’s specifications |
| mise à jour | update | The database changes because the territory changed |
| rattrapage d’actualité | currency catch-up | The database was out of date; it is brought up to the current state of the ground |
| rattrapage de spécification | specification catch-up | The representation is corrected or brought into line with the specifications |
| enrichissement | enrichment | New kinds of objects are added, without the ground having changed |

---
## Part 1 — Change detection: what lies behind the term?
*Échanger* no. 323
At IGN, we have been doing change detection for more than twenty years. For years we have been tracking change so that our databases are as current as possible. So what exactly are we talking about?
### Being up to date
Whether it is the BD Uni, the RPG, the OCS GE or other databases, change detection is at the root of keeping our data up to date. For several years now, we have been detecting new buildings or soil sealing in aerial images, and relying on our partners and their data to anticipate new roads, trails or commercial zones. This keeps the data as close as possible to what is currently on the ground.
As our command of artificial intelligence grows, we can imagine automating these processes: automatically detecting changes between two images (aerial or satellite), using language models (such as ChatGPT) to pick out useful information from the minutes of a municipal council meeting without having to read them, and aggregating multiple indicators of change to target our actions.
And what about acquisitions? We could put a particular focus where we know the ground has changed. In a way, this would close the update loop between raster and vector data. The goal: up-to-date images, as close as possible to the reality on the ground.
### Seeing the evolution
On top of this need for currency comes a demand to visualise how the territory evolves. Knowing where changes have occurred is a way of guiding updates, but that is not its only use. Being able to observe the territory’s evolution is something our partners ask for: for example, to know which atlases — the paper maps carried in every fire-brigade emergency vehicle — need reprinting.
The evolution of the territory on specific topics is also highlighted: the shifting coastline, forest renewal, the evolution of brownfield sites… all of them new thematic products that it would be useful to make available.
### Optimisation and gains
Behind automatic change detection there are also more pragmatic needs: optimising acquisition capacity, allowing more frequent observation of the territory, and shortening the delay between detecting a change in a source and making it available in the database — all without reducing data quality.
### In the end, change detection has many facets
Change detection covers all of this: being able to follow how the territory evolves, having up-to-date data, and supporting operators by automating what can be automated. And it concerns raster, vector and text data alike.

---
## Part 2 — What does “change” mean to you?
*Échanger* no. 325 · By Floryne Roche, DDC
*Writing the roadmap on change detection quickly showed that the same words don’t mean the same thing to everyone. So, to communicate well between teams, let’s agree on what the terms mean. The second episode of a two-part series to help us understand each other better.*
### What is a change?
The territory is constantly changing: trees grow, fields are mown, buildings go up, traffic directions are altered, land is sealed, river flows vary, town-hall opening hours change… For some of IGN’s products and processes, these changes call for a particular action. For others, they don’t.
In our context, a change is a modification of the real ground “seen through the specifications” — what we call the *nominal ground* — of a given product, between two dates.
During a production process, we sometimes compare two different reference datasets (BD Uni and orthophoto, or LiDAR). We can then detect discrepancies between them, that is, between two representations of the territory.
### The territory evolves
If there is a change as defined above, the data must evolve. This modification of the database — which accounts for the appearance or disappearance of an object, or a modification of a geometry or an attribute — is an **update** (*mise à jour*).
Sometimes we know there has been no (recent) evolution on the ground, yet we detect a discrepancy between two reference datasets. This means the data in one of them is not up to date. We call this modification of the reference dataset a **currency catch-up** (*rattrapage d’actualité*).
### The database changes while the territory stays the same
Sometimes we choose to enrich a database with new objects: forest fire-protection (DFCI) tracks, car parks… In this case, the ground has not necessarily changed. We speak of **enrichment** (*enrichissement*).
Finally, we may modify or correct the representation of an object in the database: a specification check revealing a non-conformity, geometry realigned on the orthophoto, a change of specifications, added constraints… We then speak of a **specification catch-up** (*rattrapage de spécification*).
### Data is not the territory!
Four terms to remember: update, currency catch-up, specification catch-up and enrichment. They serve two purposes: understanding each other better between teams, and distinguishing more clearly what is an evolution of the territory and what is not.
*Figure caption: Distinction between enrichment, specification catch-up, currency catch-up and update. © IGN*
### Resources
- Fuller definitions are on the SV3D intranet, in the first part of the document *Plan d’action du SV3D sur la détection du changement* (SV3D action plan on change detection).
- The change detection roadmap: [https://www.ign.fr/institut/feuille-de-route-detection-de-changements-2025-2035](https://www.ign.fr/institut/feuille-de-route-detection-de-changements-2025-2035)