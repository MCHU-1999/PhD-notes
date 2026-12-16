---
notion-id: 41a4d8a9-b221-80f8-bf14-f2308855041a
---
**Abbreviations used:** FDR = *feuille de route* (roadmap) · DCHAN = *détection de changement* (change detection) · SV3D = IGN’s 3D vector data service · S1 2027 = first half of 2027 · *stage* = internship

---
## The e-mail from **Floryne**
Hello Bruno, Ming-Chieh,
Here are some of the resources mentioned this morning, several of which were already shared in the chat.
### Change nomenclature
- The [interim report](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/FdR_DCHAN_Rapport_interm%C3%A9diaire_v2.5.5.pdf?d=w16a2eb8f3f574f29802ae7984be7e325&csf=1&web=1&e=PHb5II) of the change detection roadmap.
- Proposed vocabulary: [SV3D objectives and action plan](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/Objectifs_%26_Plan_d_action_SV3D_DCHAN.pdf?d=w061eaf23b53b449d8df8a3d8353b7589&csf=1&web=1&e=0FgsMO), part 1: change detection vs discrepancy detection; update, currency catch-up, specification catch-up, enrichment.
- Summaries in *Échanger*, the internal magazine:
	- [dircom Échanger 323](https://www.calameo.com/read/0011885829b5e4b03a7e5?authid=AqlCDc2NNyUo) (page 26)
	- [IGN intranet | Échanger 325](https://intranet.ign.fr/Pages/Echanger325.aspx) (page 18)
	- Translated: 
		[[ign_change_detection_articles_EN]]

### How should genealogy be tracked?
In addition to the resources shared in the chat:
- [2026-03-06_note_datationBati.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/2026-03-06_note_datationBati.pdf?d=w4be76583789e4f6988d9525d87657ab1&csf=1&web=1&e=PbBpbP) (note on dating buildings), section 3.2, which briefly explains how genealogy is handled in the RNB.
> [!note]+ Sum up
> In Section 3.2 of `2026-03-06_note_datationBati.pdf`, building genealogy in the Référentiel National du Bâtiment (RNB) is managed using structured lineage fields that track parent-child relationships during structural changes:
> - **Building Merges (*****Fusions*****)**:
>     - When multiple buildings are combined into a new structure, a new building entry is generated with `event_type` set to `merge`.
>     - The new building lists all predecessor building identifiers in an array attribute called `parent_buildings` (e.g. `["ID1", "ID2", "ID3"]`).
>     - The new building is set to active (`is_active: 1`), while all original parent building entries are marked inactive (`is_active: 0`).
> - **Building Splits (*****Scissions*****)**:
>     - When a single building is divided into multiple units, the original parent building is deactivated (`is_active: 0`) with `event_type` set to `split`.
>     - The resulting sub-buildings are created with `is_active: 1`, `event_type: split`, and cite the original building's identifier within their `parent_buildings` attribute.
- The same document shows, in section 2.2, how things are currently handled in the BD Uni, and the difficulties this can cause.
- Attached [exemples_cas_datation_bati.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/exemples_cas_datation_bati.pdf?d=wee221a195b524b56be9dc56a2574cea3&csf=1&web=1&e=KdeTFR), a document by Elliot pointing out that the very question of whether to delete and re-capture, merge, or capture alongside does not necessarily have an immediate answer. This is why I couldn’t give a straight answer to your first question.

This genealogy problem is what blocks us from dating when buildings appeared. An internship was supposed to be offered for 2027 on reconstructing genealogy from the current BD TOPO (if an expected recruitment goes through; otherwise I won’t have the resources to supervise it).
### On the BD Uni
Key resources:
- Everything about the BD Uni, including how to access it: [bduni:la_bduni_pour_les_nuls [Pomme documentation]](https://pomme.ign.fr/Services-Web/Documentation-Pomme/doku.php?id=bduni%3Ala_bduni_pour_les_nuls) (“the BD Uni for dummies”). For Ming-Chieh: in case you don’t know it, there’s a book series called *For Dummies* in the US (*pour les nuls* in French) that explains all kinds of subjects assuming the reader has no prior knowledge. So there’s no insult intended in the title, only a wish to be accessible 😉
	[[BDUni for beginners]]
- [BD Uni documentation](https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/): THE BD Uni specification documentation, with all the attributes, capture instructions and what is included in the specifications (with a handy search tool at the top left). In particular:
	- Buildings: [Bâtiment - Documentation BDUni](https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/?id_theme=61&id_classe=331)
	- The object state attribute: [Bâtiment - Documentation BDUni](https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/?id_theme=61&id_classe=331#attribute_473)
	- Greenhouses: [Bâtiment - Documentation BDUni](https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/?id_theme=61&id_classe=331#attribute_value_478)
	- Translated PDF:  https://github.com/MCHU-1999/FR-to-EN/blob/main/output/batiment-bduni.en.pdf 
- Also this article: [Tout savoir sur les bâtiments de la BD TOPO® et le lien avec le RNB | IGN | Aide | cartes.gouv.fr](https://cartes.gouv.fr/aide/fr/partenaires/ign/generalites-ign/actualites/2026-09-bd-topo-rnb/)
	- Translated: 
		[[BD-TOPO x RNB — notes]]

### On change detection and how it breaks down into steps
At IGN, updates based on change detection follow the steps below, at least algorithmically, even if in practice some or all of the steps are merged (see [Synthèse_complète.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/2026-06-05_Synth%C3%A8se_compl%C3%A8te.pdf?d=w76ceaf2f71c84273bfe134647ca54f05&csf=1&web=1&e=5nf59c), slides 6 and 7).
> [!note]+ **Page 6 sum up**
> 1. **Étape 1: Détection de zones potentielles de changement**
>     - **Goal**: Detect candidate change areas to generate raw **alerts** (*alertes*).
>     - **Inputs & Methods**: CosIA AI discrepancy detection, DCHAN orthoimage comparisons, public signalings, partner data differentials (Sitadel, Ineris, GPU), and documentary monitoring.
> 2. **Étape 2: Validation de zones de changement**
>     - **Goal**: Filter alerts into validated **notifications** (*signalements*).
>     - **Inputs & Methods**: Image wall restitution (*mur d'image*), RPG alert transformation, and reliable partner signals.
> 3. **Étape 3: Saisie du changement (géométrie et attributaire)**
>     - **Goal**: Digitise the physical **object** (*objet*) geometries and descriptive attributes.
>     - **Inputs & Methods**: Photogrammetric restitution, building footprints via FFL, operator entry, GPS traces, and vectorisation.
> 4. **Étape 4: Validation de la saisie**
>     - **Goal**: Verify the quality of newly digitised geometric objects.
>     - **Inputs & Methods**: Image overlay comparisons and automated quality scoring.
> 5. **Étape 5: Intégration / mise en cohérence**
>     - **Goal**: Merge validated objects into the master reference database while maintaining cross-theme consistency.
>     - **Inputs & Methods**: GCVS reconciliation, controller/DDT checks, thematic alignment, and opportunistic touchups.

In the first half of 2027, we plan to analyse whether it makes sense to combine the first two steps by cross-referencing. Hence my question: how (if at all) does what is planned in the thesis break down into steps, at least algorithmically?
What I noted were four methodologies:
1. DSM;
2. images and semantic 3D masks;
3. reproducing the 3D buildings and comparing;
4. correlation along the geometries and analysis of the correlation score.

I’m available for any of the topics mentioned here. In particular, let me know if you see value in an intermediate presentation for the internship (a bibliography on genealogies?).
## What each document says?
### 1. `FdR_DCHAN_Rapport_intermédiaire_v2.5.5.pdf` (April 2024)
- **Link: **[FdR_DCHAN_Rapport_intermédiaire_v2.5.5.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/FdR_DCHAN_Rapport_interm%C3%A9diaire_v2.5.5.pdf?d=w16a2eb8f3f574f29802ae7984be7e325&csf=1&web=1&e=2MSIwI)
- **Date**: 15 April 2024
- **What it describes**: This is an **interim strategic roadmap** on automated change detection at IGN. It provides a scientific panorama of AI, optical, radar, and 3D change detection techniques, assesses the specific update needs across IGN's main geographic databases (such as BD Uni, RPG, OCS-GE, and LiDAR HD), reviews past internal experiments, and outlines recommendations and thematic workshops to guide IGN's long-term strategy.

### 2. `Objectifs_&_Plan_d_action_SV3D_DCHAN.pdf` (Mid-2024)
- **Link: **[Objectifs_&_Plan_d_action_SV3D_DCHAN.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/Objectifs_%26_Plan_d_action_SV3D_DCHAN.pdf?d=w061eaf23b53b449d8df8a3d8353b7589&csf=1&web=1&e=8J6AqV)
- **Date**: Mid-2024 (Slide deck summarizing the April 2024 interim report)
- **What it describes**: This is an **action plan presentation** tailored for the SV3D project team. It synthesises foundational definitions (distinguishing ground *changes* from dataset *discrepancies*), outlines core strategic goals (evaluating change detection tools, establishing the DCHAN product, and sharing mutualized technical blocks), and details operational governance structures such as the AI Network and LiDAR HD network.
- Here’s the translation:
	[[SV3D_change_detection_action_plan_EN]]
- Here’s a related document:
	[[IGN_change_detection_roadmap_EN]]

### 3. `exemples_cas_datation_bati.pdf` (Late 2025 / Early 2026)
- **Link: **[exemples_cas_datation_bati.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/exemples_cas_datation_bati.pdf?d=wee221a195b524b56be9dc56a2574cea3&csf=1&web=1&e=5Le1Ub)
- **Date**: Circa 2025–2026 (Companion case study document)
- **What it describes**: A visual **casebook illustrating building dating edge cases** (*datation du bâti*) using multi-year aerial imagery (2013–2023). It details why assigning an exact "date of appearance" is complex in practice, presenting real-world scenarios such as foundation stages, building extensions, partial demolitions, and merged structures.

### 4. `2026-03-06_note_datationBati.pdf` (March 2026)
- **Link: **[2026-03-06_note_datationBati.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/2026-03-06_note_datationBati.pdf?d=w4be76583789e4f6988d9525d87657ab1&csf=1&web=1&e=JWawXb)
- **Date**: 6 March 2026
- **What it describes**: A targeted **technical note on building dating methodology**. It evaluates 2025 experiments by SV3D and IGNfab to date buildings using historical aerial image stacks. It establishes data modeling rules for extensions, partial destructions, building genealogy, and RNB database comparisons, while proposing five low-cost operational actions for IGN.

### 5. `2026-06-05_Synthèse_complète.pdf` (June 2026)
- **Link: **[2026-06-05_Synthèse_complète.pdf](https://ignf-my.sharepoint.com/:b:/r/personal/ming-chieh_hu_ign_fr/Documents/BD-TOPO/2026-06-05_Synth%C3%A8se_compl%C3%A8te.pdf?d=w76ceaf2f71c84273bfe134647ca54f05&csf=1&web=1&e=IdGmgu)
- **Date**: 5 June 2026
- **What it describes**: A **comprehensive investigation summary report** on IGN's change detection architecture. It establishes the practical **5-step operational workflow** (Detection → Alert Validation → Digitisation → Quality Check → Database Integration), evaluates continuous vs. user-driven update strategies, and addresses financial, resource, and organizational trade-offs.

## Other resources from chat
- RNB: [Accueil | Référentiel National des Bâtiments](https://rnb.beta.gouv.fr/)
- RNB API: [Liste des API et outils du RNB | Documentation RNB](https://rnb-fr.gitbook.io/documentation/api-et-outils/liste-des-api-et-outils-du-rnb)
- CSTB, Project BDNB360 for facades + panoramas: [www.cstb.fr](https://www.cstb.fr/getmedia/49dd691b-94ba-44ef-9bb3-25da75d46036/Journee-de-la-Recherche-2026.pdf?#page=33)
- Towards a mesh based, structured 3D representation of cities: [Towards a mesh based, structured 3D representation of cities](https://theses.hal.science/tel-05043918)

