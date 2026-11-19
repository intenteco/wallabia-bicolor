# *Wallabia bicolor* (Desmarest, 1804) — Swamp Wallaby

**Repository:** `https://github.com/intenteco/wallabia-bicolor`  
**Taxon Locators:** `urn:qualia:taxon:wallabia_bicolor` · `did:q42:taxon:wallabia_bicolor`  
**Work-Packet Status:** `ECO-WP-03A` (Species Ontology, `.q42` Compilation & Claims Dossier) complete; `ECO-WP-03B` (3-Layer Zoological CAD, 24-Joint PGA Rig, `.hmc` & Orthographic Previews) and `ECO-WP-GATE-W1` human review pending.

---

## 1. Taxonomic Concept & Verified Identifiers

*Wallabia bicolor* (Desmarest, 1804) is the sole living member of the monotypic macropodid genus *Wallabia* Trouessart, 1905. It possesses the lowest and most derived diploid karyotype in Macropodidae ($2n = 10$ female `XX` / $2n = 11$ male `XY1Y2` compound sex-chromosome system), along with diagnostic dental retention of the permanent third premolar ($P3$) adapted for selective woody browsing.

| Scheme | Identifier / URI | Status | Notes |
|---|---|---|---|
| Qualia Taxon URN | `urn:qualia:taxon:wallabia_bicolor` | Asserted | Primary QualiaDB concept URI |
| Q42 DID Locator | `did:q42:taxon:wallabia_bicolor` | Asserted | Unallocated mathematical locator |
| Australian Faunal Directory (AFD) | `https://biodiversity.org.au/afd/taxa/c28d755d-229c-47d7-a6ea-7920f636f531` | Verified | Accepted taxon *Wallabia bicolor* (Desmarest, 1804) |
| Atlas of Living Australia (ALA) | `https://bie.ala.org.au/species/https://biodiversity.org.au/afd/taxa/c28d755d-229c-47d7-a6ea-7920f636f531` | Verified | Species profile & regional records |
| GBIF Backbone (Species) | `https://www.gbif.org/species/2440149` (`GBIF:2440149`) | Verified | Accepted species (*Wallabia* genusKey `2440148`) |
| NCBI Taxonomy | `NCBITaxon:9330` | Verified | *Wallabia bicolor* (genus `NCBITaxon:9329`) |
| GBIF `2440154` (Conflict Audit) | `https://www.gbif.org/species/2440154` | Disputed | Cited in ECO-WP-03A prompt; resolves to *Lagorchestes* Gould, 1841 in GBIF API |
| GBIF `2440182` (Legacy Audit) | `https://www.gbif.org/species/2440182` | Retired | Legacy entry in `east_coast_fauna_64.ttl`; returns HTTP 404 |

---

## 2. Anatomical Subsystems (`UBERON`)

All anatomical parts are keyed to `UBERON` identifiers in [`ontology/taxon.ttl`](ontology/taxon.ttl) and [`ontology/index.ttl`](ontology/index.ttl):

- **Osteology (`UBERON:0001434`, 24-joint macropod rig):**
  - Cranium & mandible (`UBERON:0003129`) with diprotodont procumbent lower incisors and bilophodont browsing molars (`UBERON:0001759`)
  - Cervical/thoracic/lumbar spine (`UBERON:0001130`), thoracic ribcage & sternum (`UBERON:0002228`)
  - Pectoral girdle & 5-digit manus (`UBERON:0002102`)
  - Pelvic girdle (`UBERON:0001271`) & marsupial epipubic bones supporting the pouch (`UBERON:0003661`)
  - Z-fold femur/tibia/fibula (`UBERON:0000981`), syndactylous hind pes (`UBERON:0002387`) with reduced grooming digits II–III (`UBERON:0001452`) and hypertrophied elongated 4th metatarsal (digit IV) + lateral digit V
  - Caudal vertebrae & ventral chevron bones (`UBERON:0001095`)
- **Myology (`UBERON:0001630`):**
  - Masticatory/cervical (`UBERON:0003662`), epaxial erector spinae (`UBERON:0002255`), pectoral/intercostal (`UBERON:0002356`), forelimb flexors (`UBERON:0003663`), gluteal/biceps femoris haunch propulsors (`UBERON:0001377`), gastrocnemius-soleus coupled to the elastic Achilles tendon spring (`UBERON:0001388`, $k \approx 42{,}000\text{ N/m}$, up to $7.4\%$ strain), and caudal counterbalance musculature (`UBERON:0014796`).
- **Countershaded Pelage & Sensory Integument (`UBERON:0002416` / `UBERON:0002099`):**
  - Dark charcoal-brown to sooty dorsal coat
  - Warm rufous-orange to ochre chest, belly, and inner pouch margin
  - Diagnostic light buff-to-ochre cheek stripe extending from the mouth corner toward the ear base
  - Dark sooty-black muzzle/rhinarium, forepaws, hind pes, and long tapered muscular tail (`UBERON:0002415`; regional pale tail-tip variation preserved as instance parameter)
  - Cupped mobile external pinnae (`UBERON:0001757`) with deep inner concha bowl

---

## 3. Biophysical, Morphometric, Allometric & ROM Parameters

| Parameter | Range / Value | Notes |
|---|---|---|
| Head–body length | `0.66 – 0.85 m` | Adult morphometric range |
| Tail length | `0.64 – 0.86 m` | Long, thick, muscular counterbalance tail |
| Standing crouched height | `0.58 – 0.72 m` | Low head-down browsing posture |
| Adult mass | `13.0 – 20.5 kg` | Sexually dimorphic: females `13.0–15.5 kg`, males `16.0–20.5 kg` |
| Basal Metabolic Rate (BMR) | `24.5 W` | $\text{BMR}(M) = 2.86 \cdot M^{0.75}\text{ W}$ (marsupial allometry; $T_b \approx 36.3^\circ\text{C}$) |
| Achilles elastic energy storage | $U = \frac{1}{2}k_{\text{achilles}}\Delta L^2$ | $k \approx 42{,}000\text{ N/m}$, max strain $\approx 7.4\%$ |
| Locomotor modes | Pentapedal browse (`0.6–1.4 m/s`) / Saltatorial hop (`4.5–13.2 m/s`) | Low head-down pitch (`-0.45` to `-0.20` rad) when browsing; cryptic freeze before zig-zag flight |

### Joint Range of Motion (`q42:rom:*`, Radians)

| Joint | Healthy Min (rad) | Healthy Max (rad) | Injury Threshold (rad) | Post-Injury Guarding |
|---|---|---|---|---|
| `hip` | `-0.55` | `+1.45` | `1.65` | `q42:obligateInjuredAsymmetricLimpGait` |
| `knee` | `-1.75` | `-0.12` | `-1.95` | `q42:obligateInjuredAsymmetricLimpGait` |
| `ankle` | `-0.95` | `+1.15` | `1.32` | `q42:obligateInjuredAsymmetricLimpGait` |
| `shoulder` | `-0.65` | `+1.15` | `1.35` | `q42:obligateForepawProtectiveGuarding` |
| `elbow` | `-1.65` | `-0.10` | `-1.85` | `q42:obligateForepawProtectiveGuarding` |
| `spine` | `-0.48` | `+0.62` | `0.78` | `q42:obligateNociceptiveEarPinBack` |
| `neck` | `-0.75` | `+0.65` | `0.92` | `q42:obligateNociceptiveEarPinBack` |
| `tail` | `-0.65` | `+0.75` | `0.95` | `q42:obligateInjuredAsymmetricLimpGait` |

### `InstanceState64` Ontogenetic Stages

Deterministic 64-byte per-instance phenotype parameterization (`seed`, `ontogenetic_age_norm`, `height_scale`, `site_vigor`, `environmental_stress`, `sex_dimorphism_flag`, `pouch_occupancy_flag`, `coat_melanin_shift`, `tail_tip_albinism_01`) spans:
1. `pouch_young` (`0.00–0.18`)
2. `juvenile_at_foot` (`0.18–0.38`)
3. `subadult` (`0.38–0.60`)
4. `adult_female` (`0.60–1.00`, `2n=10 XX`, continuous embryonic diapause capable)
5. `adult_male` (`0.60–1.00`, `2n=11 XY1Y2`)

---

## 4. Ecology & South-Eastern Australian Biocultural Provenance

- **Diet & Trophic Links (`ro:0002470`):** Selective woody and fern browser consuming *Pteridium esculentum* (Austral bracken, despite cyanogenic/ptaquiloside toxins), *Dicksonia antarctica*, *Acacia dealbata* and understory shrubs, *Eucalyptus* foliage/seedlings (including *E. dalrympleana*), and subterranean hypogeous fungi/truffles (*Mesophellia* / *Hysterangium* spp.), acting as an ectomycorrhizal spore dispersal vector.
- **Regional Evidence Scope:** NSW NPWS Swamp Wallaby profile and Kosciuszko National Park Plan of Management (p. 71, year-round subalpine presence) provide scoped regional context without asserting occurrence at every microsite.
- **Biocultural Custodianship (Social Permissive Commons `SPC`):**
  Attributed across **Bundjalung, Gumbaynggirr, Gadigal, Yuin, Ngarigo, Walgalu, GunaiKurnai, Wurundjeri, and Boonwurrung Country** under Local Contexts TK/BC and CARE Principles.

---

## 5. Repository Artifacts & Verification

| Artifact | Purpose | Status |
|---|---|---|
| [`synth.project.json`](synth.project.json) | Synth project descriptor (`synth.project/v1`) | Authored |
| [`.synth/bookmarks.json`](.synth/bookmarks.json) | Authoritative AFD, ALA, GBIF, NCBI, NSW NPWS, Kosciuszko POM, TERN & TK/BC URLs | Authored |
| [`.synth/jobs.json`](.synth/jobs.json) | Reproducible Turtle → `.q42` compile job definitions | Authored |
| [`ontology/taxon.ttl`](ontology/taxon.ttl) | Taxon concept, `UBERON` subsystems, ROM bounds, `InstanceState64`, trophic & Country graph | Compiled (`500` quins) |
| [`ontology/index.ttl`](ontology/index.ttl) | DCAT dataset & distribution manifest | Compiled (`70` quins) |
| [`dist/taxon.q42`](dist/taxon.q42) | Sealed NQuin taxon & biophysical ontology | Compiled & queried via `query_sparql` |
| [`dist/index.q42`](dist/index.q42) | Sealed NQuin package index | Compiled & queried via `query_sparql` |
| [`dossier/claims.json`](dossier/claims.json) | Pinned 193-row claims ledger (`2026-10-24.2`) + `WALLABY-01..16` | Initialized (`reported_status: "incomplete"`) |
| `source/wallabia-bicolor.vibe` / `.hmc` / `previews/` | 3-layer zoological CAD, 24-joint rig & orthographic renders | Pending `ECO-WP-03B` |
