---
notion-id: 28c4d8a9-b221-8250-8622-816f5352d91f
---
## 1. BDUni or BD TOPO?
The **BDUni** is the production database, continuously fed by more than a hundred data collectors and various collaborative processes. It is not exposed directly outside IGN.
The **BD TOPO®** is one of the databases released to our users; it contains the topographic and address components of the RGE (*Référentiel à grande échelle*, the large-scale reference dataset). BD TOPO® is a subset of the BDUni, derived directly from it through a mechanism of views. To go from the BDUni to the BD TOPO®, some restructuring is applied to certain classes, with a daily refresh.
Besides the BD TOPO®, the BDUni contains medium-scale data, data used exclusively by the cartography pipeline, metadata, and management data useful to the collectors.
In database terms, “BDUni” refers to the single database that contains:
- **In the **`**public**`** schema:** the raw production tables, which are never exposed directly outside IGN. These tables contain the data for all territories, in different projections.
- **In the seven **`**bdtopo_xxx**`** schemas:** the views that make up the BD TOPO, one per territory with a uniform projection, which may be exposed directly outside IGN. Some views rely on intermediate data refreshed every day (external schema). The seven BD TOPO schemas are:
	- `bdtopo_fxx`: Metropolitan France – projection 2154
	- `bdtopo_glp`: Guadeloupe (with Saint-Martin and Saint-Barthélemy) – projection 5490
	- `bdtopo_mtq`: Martinique – projection 5490
	- `bdtopo_guf`: French Guiana – projection 2972
	- `bdtopo_spm`: Saint-Pierre-and-Miquelon – projection 4467
	- `bdtopo_reu`: La Réunion – projection 2975
	- `bdtopo_myt`: Mayotte – projection 4471
- **In the **`**documentation**`** schema:** the whole “metabase”, i.e. the tables describing the structure of the BDUni (the meta-model) and its documentation.

The other schemas are management schemas.
The documentation is available here: [https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/](https://pomme.ign.fr/SV3D/Documentation-BDUni-v2/). It clearly distinguishes what is released (BD TOPO®) from what is not.

---
## 2. Querying the BDUni or the BD TOPO® with PostgreSQL on the IGN network
### The consultation BDUni: for the freshest data
The consultation BDUni is a real-time copy of the production database. It therefore gives access to the freshest data… but also to production errors: let’s not forget that the BDUni is a working database.
The consultation database gives access either to the “raw” production tables (`public` schema) or to the data in the BD TOPO® model (seven `bdtopo_xxx` schemas, one per territory, updated daily overnight).
**Connection parameters:**
- Host: `bduni_consult.ign.fr` (currently an alias of `babylone.ign.fr`)
- Port: 5432
- Database: `bduni_france_consultation`
- Login and password: request them from the [Tools Unit (Pôle outils)](mailto:tac_outils@ign.fr), specifying the intended use.

A summary of the different databases is on the [Database connections](https://pomme.ign.fr/Services-Web/Documentation-Pomme/doku.php?id=bduni%3Autilisateurs_et_schemas) page (section 6 below).
### The release BDUni: for checked and cleaned data, updated quarterly
The release BDUni (*BDUni de diffusion*) is generated every three months (mid-March, mid-June, mid-September and mid-December) after reinforced checking and cleaning operations called “pre-release operations” (*opérations de pré-diffusion*). It is the database used to produce the quarterly editions of the BD TOPO®. It should preferably be used when you don’t need very fresh data, but do need well-checked data.
**Connection parameters:**
- Host: `bduni_diff.ign.fr` (alias of `calliope`)
- Port: 5432
- Database: `bduni_diffusion`
- Login and password: request them from the [Tools Unit (Pôle outils)](mailto:tac_outils@ign.fr), specifying the intended use.

> **Note:** On this server, the current quarter’s database is called `bduni_diffusion`. Databases from previous editions are also there, named `bduni_diffusionXXY`, where XX is the year and Y the release number (Y=1: mid-March; Y=2: mid-June; etc.). Example: `bduni_diffusion193` means “release database 2019, mid-September edition”.

> **Note:** Edition 1 of each year, the mid-March one (`bduni_diffusion231`, `bduni_diffusion241`, etc.), is called the **“millésime”** (vintage). It is the reference edition for users who only update their data once a year.

---
## 3. A few reminders for working with the BDUni
### Territories and projections
The production tables (those in the `public` schema) mix projections. In PostGIS, the declared projection is 0, but the data really are projected in the legal projections of each territory. Every table has a `gcms_territoire` field indicating the territory (three-letter code). The `gcms_territoire` table gives information about each territory (SRID, extent).
The question doesn’t arise for the BD TOPO®: each of the seven `bdtopo_xxx` schemas contains the data of a single territory only (and therefore a single projection).
### Destroyed objects
The production tables (`public` schema), like those of the BD TOPO® schemas, contain destroyed objects. To filter them out, apply the clause `WHERE NOT gcms_detruit`.
### Multiple geometries
All tables contain:
- The `geometrie` column: the object’s geometry.
- The `gcvs_empreinte` column: a line, which is the diagonal of the bounding box of the object’s geometries over time… This column is used by the GCVS mechanism and does not need to be used in standard use.

Some tables additionally contain:
- A `geometrie_ge` column, which provides a more meaningful geometry than the object’s initial geometry, which is a point. Examples:
	- Administrative units: for municipalities (*communes*), the geometry is a point; `geometrie_ge` holds the municipality’s true polygon geometry.
	- For “complex” objects that are aggregations of segments (numbered or named roads, railways, watercourses): the base geometry is a point; `geometrie_ge` holds the true line geometry.
- A `geometrie_me` column, which holds the generalised geometry suited to medium scale. Example: municipalities have a `geometrie_me` column, which is their area adapted for medium-scale representation.

When a `geometrie_ge` column exists, it will be more useful to the user, who then needs to configure something explicitly in their GIS client (since that column comes after the `geometrie` column).
### History
Every table `truc` (*“thing”*) is paired with a table `truc_h` containing its history since the BDUni went into service in 2006. Destroyed objects remain in the main table (see above). The three fields `gcms_date_creation`, `gcms_date_modification` and `gcms_date_destruction` hold the dates of the various operations. The `gcms_numrec` field numbers the transactions (the reconciliations). The `reconciliations` table records all transactions.
*(The original page includes an image showing how this works on two objects.)*
### What does “gcms” mean?
Good question: “**geographical content management system**”. It’s the name given to the technical foundation of the collaborative space (*espace collaboratif*). Since the BDUni runs on the collaborative space’s APIs, and since the history mechanism can be extended to any kind of database, the “system” fields were given the prefix `gcms_` to distinguish them from the business (domain) fields.

---
## 4. Accessing the BD TOPO like an external user
### Accessing the “D+1” BD TOPO from the collaborative space
Like any external user, you can access the “D+1” (*J+1*) BD TOPO from the collaborative space, [https://espacecollaboratif.ign.fr/](https://espacecollaboratif.ign.fr/), which lets you view the BD TOPO as a stream or make custom extractions in Shapefile format, and even differential extractions.
The BD TOPO exposed on the collaborative space is refreshed every night (hence “D+1”, i.e. the next day). It’s called BD TOPO and not BDUni because this site is for users outside IGN, who are not meant to use the BDUni directly.
### Downloading the quarterly “off-the-shelf” BD TOPO editions from the professional site
Like any external user, you can request to download the BD TOPO from [http://professionnels.ign.fr/](http://professionnels.ign.fr/). You can create an account with an IGN email address and ask DP/SDPU for free access to the data. The “off-the-shelf” BD TOPO is refreshed every quarter. Its release formats are:
- Department-level or region-level extents, legal projections, Shapefile format
- National extent (all territories), geographic coordinates, PostgreSQL format.

---
## 5. A raster view of the BDUni: the “D+1 Map” (*Plan J+1*)
The D+1 Map is a large-scale cartographic visualisation of the BDUni’s essential data (buildings, roads, hydrography, railways, activity zones, etc.). It does not show all of the BDUni’s data, far from it (addresses and vegetation are missing, for example). It is refreshed daily.
It is not a product, but a tool for the collectors and for the collaborative systems (the collaborative space, the municipal address service *guichet adresse mairie*). It is available on the Géoportail (search for “Plan J+1” in the search bar), or internally at IGN on this site: [http://bduniv2.ign.fr/](http://bduniv2.ign.fr/).

---
## 6. Database connections
The port is the default port, 32. *[Translator’s note: this is most likely a typo for 5432, the PostgreSQL default given in section 2.]* The domain name `ign.fr` is optional on the IGN network.
- The **production** server holds the production database, updated 24/7.
- The **consultation** server holds the `bduni_france_consultation` database, an exact copy of the production database; every change made in the production database is replicated there.
- The **release** server holds the quarterly released databases (the latest is named `bduni_diffusion`; previous ones are suffixed with the year and quarter of the pre-release).
- The **pre-production** database, `bduni_preprod`, is a quarterly copy of the production database, used for tests or trials without affecting the BDUni itself.

| Use | Server (host) | Database name | Original name |
| --- | --- | --- | --- |
| Consultation | `bduni_consult` | `bduni_france_consultation` | babylone |
| Production | `bduni_prod` | `bduni_france` | patafix |
| Release and pre-release | `bduni_diff` | `bduni_diffusion`, `bduni_diffusionXXX`, … | calliope |
| Pre-production | `bduni_preprod` | `bduni_preprod` |   |

See also the BDUni consultation page (section 2).
### Users / passwords
- `**invite**`: can view the databases and almost all tables in the `public` schema.
- `**pbm**`: can additionally create, modify or delete tables in the `pbm` schemas. Use of this account must be requested from the administrator.
- `**gcvs311**`: reserved for transactions by the Ogre / GCVS / Gecoconcept modules, on the production database.
- `**bduni**`: reserved for the database administrators.

### Main schemas
- `**public**`: the BDUni data
- `**pbm**`: used for work by the OVT support unit
- `**acid**`: used for ACID updates
- `**partenaire**`: for storing partners’ data
- `**suivi_production**`: used for production-progress metadata
- `**bdtopo_xxx**`: data in BD TOPO® format, for territory xxx
- `**recserveur**`: in the production database, location of the centralised reconciliation tables. Usable with the `recserveur` account; use of this account must be requested from the administrator.
- `**datac**`** and **`**dtxxx**`: for DATAC data.

More details in “BDUni or BD TOPO” (section 1).

---
## 7. SV3D/OVT internal backups of the BDUni
The data in the schemas `acid`, `agire`, `cir_temp`, `documentation`, `iris`, `navigabilité`, `partenaire`, `pbm`, `predif`, `processus_divers`, `ref_batiment`, `suivi_production`, `unlocode` and `zbdu` are backed up weekly into one (large) pgsql `.tar` file, by Jean.
Some tables of the `suivi_production` schema are backed up daily by Pomme onto `store_sbv`, together with the Pomme backup, by Guillain. These tables are: `zipva_contenu_reference`, `zipva_emails`, `sql_email`, `carte_thematique`, `contrpredif_liste_acocher`.
`**pbm**`** schema:**
- Tables are cleaned up: they are prefixed with `z_` after three months, and deleted after another three months, **unless** the table comment contains something other than a date and is not empty.
- Views and functions are never deleted.