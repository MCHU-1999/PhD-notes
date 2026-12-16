---
notion-id: 41a4d8a9-b221-806e-ad50-ef0a10837c58
---
## Summary
IGN is synchronising the buildings of BD TOPO with the RNB, the national building register, so every BD TOPO building carries a persistent RNB identifier. The changes start with the December 2026 edition and aim for a full match by end of 2027. The announcement was updated on 22 September 2026.
- **BD TOPO buildings:** started in the 1990s from older map databases and aligned with the cadastral plan in 2010. Footprints are now updated mainly by photogrammetric restitution from IGN aerial images: about thirty departments are flown each year, so nearly every building over 20 m² is captured every three years. Some areas also use local reference data, for example Strasbourg and Lille.
- **RNB:** a public digital service launched in 2021 (as Bat-ID), now being made permanent within IGN. It lists all buildings in France and gives each a unique, persistent identifier, the ID-RNB. It was initialised from the BDNB (CSTB) and BD TOPO, and is maintained from BD TOPO, local address databases and contributions through its API and editing tools: over 650,000 by mid-2026.
- **Building definition:** the RNB community and the CNIG have proposed a new shared definition of what counts as a building.

## Key changes
The RNB link first entered BD TOPO in 2024, in two forms: a point layer `batiment_rnb_lien_bdtopo`, and an attribute `identifiant_rnb` on each building where a match was possible. The synchronisation now proceeds in three steps.

| Step | What changes | When |
| --- | --- | --- |
| 1. Remove very small buildings | About 600,000 objects under 5 m² (cadastral leftovers: split buildings, tiny balconies) are merged into the adjacent main building or deleted, since they don’t count as buildings in the RNB sense | Done by Oct 2026, visible from the Dec 2026 edition |
| 2. Refresh the RNB point layer | `batiment_rnb_lien_bdtopo` updated weekly and redistributed in BD TOPO and BD TOPO Express; RNB building footprints may be released alongside the points | Weekly from Dec 2026; footprints planned for Mar 2027 |
| 3. Update `identifiant_rnb` on buildings | Set wherever one RNB point matches one BD TOPO footprint unambiguously, about 93% of buildings | Dec 2026 edition; 100% targeted by end 2027 |

The remaining 7% fail because the two databases split buildings differently. The RNB was initialised from the BDNB, which follows cadastral boundaries, so one building on the ground can be two RNB buildings. The BD TOPO and RNB teams are resolving these cases, keeping existing ID-RNBs wherever possible.
## Relevance to the PhD
The ID-RNB gives France a national, persistent building identity, which the change data model can reuse instead of inventing its own.
- **Object identity:** the ID-RNB plays the role of a stable identifier across versions, like `identifier` in CityGML 3.0. Each model version could keep its own object ID while sharing the building’s ID-RNB.
- **Same update cycle and source:** BD TOPO footprints are already re-captured every three years by restitution from IGN aerial images, the same imagery the thesis wants to use for 3D updates. Successive BD TOPO footprints could serve as 2D change references for a study area.
- **Split and merge in practice:** step 1 merges or deletes 600,000 small objects, and step 3 hits buildings split differently in two databases. These are real cases of one-to-many identity, ready-made test cases for lineage in the data model.
- **Corrections versus real change:** removing sub-5 m² objects changes the data but nothing on the ground, a clear example of a transaction with no real-world event.
- **What counts as a building:** the new RNB/CNIG definition affects the smallest unit of change, so the thesis should state whether it follows it.
- **Related products:** IGN’s product list also includes BD TOPO Différentiel, BD TOPO Historique and MNS Correl, which may provide change-only updates, past editions and an image-correlation DSM. Worth checking before building these from scratch.

## Open questions and next steps
- [ ] Does the baseline CityJSON carry BD TOPO identifiers or ID-RNBs, so models can be linked to both?
- [ ] Does the RNB keep a history of its buildings, including which IDs a split or merge came from? Check its API.
- [ ] What does BD TOPO Différentiel contain, and could it give change labels for the study area?
- [ ] Is MNS Correl available for the study area, and from which flight date?
- [ ] Follow the RNB footprint release planned for March 2027.

Questions on the integration go to [contact.geoservices@ign.fr](mailto:contact.geoservices@ign.fr).
## Sources
- [Tout savoir sur les bâtiments de la BD TOPO® et le lien avec le RNB](https://cartes.gouv.fr/aide/fr/partenaires/ign/generalites-ign/actualites/2026-09-bd-topo-rnb/), IGN, cartes.gouv.fr
- [RNB](https://rnb.beta.gouv.fr/) · [use cases](https://rnb.beta.gouv.fr/cas) · [building definition](https://rnb.beta.gouv.fr/definition) · [statistics](https://rnb.beta.gouv.fr/stats)