# Asset Upgrade & Publication Audit — `wallabia-bicolor`

- **Local Path:** `C:\github\eco-intent\wallabia-bicolor`
- **Target GitHub Repository:** `https://github.com/intenteco/wallabia-bicolor` (**Published (Stale LODs)**)
- **Asset Family:** `fauna_species`
- **Assigned Execution Batch:** **Wave 2 — IntentEco Fauna & Canopy Taxa Upgrade**
- **Involves Human Beings (`selfhood.n3` / `agency.n3`):** `False`
- **Synth `0.0.41.22` `verify-outputs` Status:** `fail`
- **Active `webizen-website` References:** `data/ewm/places/se-australia-catchment.json`, `data/ewm/places/se-australia-catchment.ttl`, `data/ewm/species-catalog.ttl`

---

## 1. Current Container, Geometry & Binary State

| Deliverable / Check | Present / Value | Notes |
| :--- | :--- | :--- |
| **`.hmc` Container (`QBDL` v1)** | `1` file(s) | `wallabia-bicolor.hmc` (`7.52 MiB`, `20` entries, valid=`True`) |
| **Streaming LODs (`dist/lods/*.10d`)** | `3` file(s) | Target: `lod0`, `lod1`, `lod2` (+ `rhizosphere` for flora) |
| **Compiled `.q42` Vaults** | `index.q42, taxon.q42, wallabia-bicolor-gtop.q42` | Target: `index.q42` + `taxon.q42` |
| **Matter `.m64` / Field `.emf` / Audio `.qac`** | `m64=1`, `emf=1`, `qac=1` | Bidirectionally coupled physical & spectral sidecars |
| **VibeScript Recipe (`wallabia-bicolor.vibe`)** | `115` morphism calls (`22` distinct) | `actuation.vibe` present: `True` |
| **Git State** | `init=True`, `commits=1`, `dirty=36` | Remote: `https://github.com/intenteco/wallabia-bicolor.git` |

### Binary `.10d` Envelope Inspection

| `.10d` File | Header | Verts / Tris | Metric AABB (`min` -> `max` m) | Diag (m) | `HOLO` `0x0306` | `MSTR` `0x0304` | `CBLD` `0x0305` | `MAT4` / `UV01` / `SKL` |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `wallabia-bicolor-pbr.10d` | `v2` | `2559` / `4800` | `[-0.1719, -0.0009, -0.9269]` -> `[0.172, 0.9401, 0.4041]` | `1.6659` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |
| `wallabia-bicolor-skinned.10d` | `v2` | `2559` / `4800` | `[-0.1719, -0.0009, -0.9269]` -> `[0.172, 0.9401, 0.4041]` | `1.6659` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL1, EONT=False` |
| `wallabia-bicolor.10d` | `v2` | `2559` / `4800` | `[-0.1719, -0.0009, -0.9269]` -> `[0.172, 0.9401, 0.4041]` | `1.6659` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |

---

## 2. Ontological, SHACL/N3 & W3C Solid Alignment Status

- **`manifest.q42.yaml` (`yaml-ld-q42` v2):** `True` | **`L0`–`L6` Strata:** `True` (`L6_QuantumPhysics`: `True`)
- **10D Coordinates:** `False` | **3 Delivery Profiles (`film`/`open_world_game`/`cartoon`):** `True` | **Component/Organ BOM:** `False`
- **N3Logic (`.n3`) Files:** `2` | **SHACL (`shapes.shacl.ttl`) Files:** `0` | **ShEx (`.shex`) Files:** `0` | **Legacy OWL Axioms Present:** `False`
- **QUDT Physical Units:** `False` | **Human-Being Grounding (`selfhood.n3` / `agency.n3`):** `False` | **W3C Solid Exit Metadata:** `False`
- **Google Colab High-RAM Ontology Burst Candidate (`synth colab`):** `True` *(strictly native QualiaDB/Synth runtime, `disallow_third_party_rdf_engines: true`)*

### Recommended External Ontology Bindings (`C:\github\lod-cloud\lod-q42-ontology-index.jsonld`)
- **`bioportal-ncbitaxon`** (*NCBI organismal classification*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)
- **`bioportal-uberon`** (*Uber anatomy ontology*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3)
- **`bioportal-vt`** (*Vertebrate Trait Ontology*, tier `T3_BioPortalApiReady`, migrate OWL -> SHACL+N3)
- **`bioportal-envo`** (*Environment Ontology*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3)
- **`geonames-semantic-web`** (*GeoNames Semantic Web*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL, **Colab High-RAM Burst**)

---

## 2B. Semantic Spatial, Horizon & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42` + `.m64`)

- **Current `GTOP` (`0x0300` Geometry-Topology Complex) in `.10d`:** `False` | **Primary Terrain/Hydrology Substrate:** `False`
- **Role in Spatial Scripting:** Zoological Ethogram, Territory & Sensory Boundary Descriptor — governs habitat niche admissibility, flight-initiation zones, locomotion clearance, and effector contact.

### Required Structured Boundary, Horizon & Socket Contracts
- **3D Locomotion & Posture Clearance Envelope:** dynamic capsule/bounding volume per gait state (`idle`, `walk/hop/swim/fly`, `burrow/perch`) + min water depth / max slope / branch-diameter bounds.
- **Concentric Behavioral Trigger Spheres (`RCC8` / `DirectSpaceState`):** `personal_space_m`, `alert_orientation_radius_m`, `flight_initiation_distance_m`, and acoustic call propagation range (`.qac`).
- **Habitat & Substrate Niche Predicates (`encode_spatial_predicates_and_situated_place_time`):** permitted/preferred terrain `GTOP` zones (`riparian_buffer`, `eucalypt_canopy`, `native_tussock_grassland`, `aquatic_pool`) and road-corridor hazard avoidance.
- **Anatomical Effector & Perch Sockets (`GTOP` 0-cells):** foot/talon ground-and-branch contact frames, jaw/beak/mandible forage point, and sensory sightline cone.

---

## 2C. Responsive `.q42` Environmental Logic, Online Botany Datasets, Variants & Foliage Architecture

- **Responsive Interaction Vault (`SLG-VM` `N3Logic` inside `.hmc`):** `dist/taxon.q42` (currently has `N3Logic` rules: `True`)
- **Multi-Variant `TwinFamilyManifest` (`variant_matrix.rs`) Present:** `True` | **`PROC` (`SectionType=18`) Procedural Seed Section:** `True`
- **Variant & Seeded Diversity Target:** Pack `TwinFamilyManifest` (`variant_matrix.rs`) inside `dist/wallabia-bicolor.hmc` covering sexual dimorphism & ontogeny: `(BiologicalPhenotype::Male, BiologicalPhenotype::Female [incl. marsupial pouch/joey or avian plumage dimorphism where applicable]) × (LifecycleStage::Juvenile, Adult, Senescent ['old'])` + `SSM1` continuous body-condition/horn/plumage PCA modes.

### Declarative Cross-Entity & Responsive Environment Rules (`.q42` + `actuation.vibe`)
- **Trophic Foraging & Host-Plant State Mutation (`N3Logic` in `taxon.q42`):** Query nearby `taxon.q42` vaults for diet-compatible `edible_biomass_g` / `nectar_ul` / `invertebrate_prey` -> navigate via `Funnel+ORCA` -> execute synchronized bite/dig/peck handshake mutating both animal metabolic reserves and target plant/soil `InstanceState64` (e.g., kangaroo grazing tussock grass, wombat digging `microseris-walteri` tubers, koala browsing eucalypt flush).
- **Conspecific & Multi-Species Startle / Alarm Propagation:** Propagate `.qac` alarm vocalizations (raven/kookaburra calls, kangaroo foot-thump, meat-ant alarm trail) and footstep/headlamp stimuli across neighboring fauna `SLG-VM` contexts.
- **Substrate & Foliage Physical Coupling:** Emit footstep/hop/burrow contact impulses onto grass (`walk-through parting`), water (`wading/platypus ripple`), and boughs (`avian landing dip`).

### Online Botany / Biodiversity Dataset Enrichment (`bookmarks=11`, `cached_ala_gbif=True`, `in_ontology=False`)
- **Australian Faunal Directory (`AFD`) + ALA (`api.ala.org.au`) + GBIF (`api.gbif.org`):** Accepted taxon concept IRI, conservation status, IBRA occurrence envelope, and diel activity profile.
- **Animal Trait & Trophic Datasets (`COMBINE` / `AVONET` / `AntWeb` + BioPortal `UBERON`, `VT`, `ENVO`):** Adult male/female body mass (`kg`), snout-vent / wingspan / tarsus dimensions (`m`), metabolic rate, diet guild (`canGrazeTaxon` host links), and locomotion speed bounds.

---

## 3. Rigging, Animation, Runtime Scripting, Triggers/Macros & Tiny-LLM (`p64`) Readiness

- **Current `.10d` Binary Sections:** `SKL1/SKL2=True` | `EONT (SectionType 17 Affordance Table)=True` | `MRP1 Morphs=True`
- **Current `source/actuation.vibe` State:** `substantive_curves` (`1660 B`, canonical `on_tick`/`on_trigger`/`on_macro` hooks=`False`)
- **Required Rigging & Articulation:** 18+ joint vertebrate biomechanical SKL2 rig (`hypermedia.kinetics.rig_biomechanical_archetype` + `compile_skl2_rig` + `bind_skin_and_morphs`): axial `pelvis_root` -> multi-segment spine/neck/head/jaw/ears, articulated `tail_0..3` counterbalance, and 4 limbs with Two-Bone/DCA foot-ground IK + `MRP1` breathing/blink.
- **Required Animation Clips / Blendspaces (`ABSM` / `NLA`):** `idle_respire_ear_scan`, `locomote_walk_hop_swim_2d_absm`, `forage_graze_dig`, `alert_posture_orient`, `vocalize_or_rest_shelter`

### Required Event Triggers (`IntentBus` / `DirectSpaceState` / Environmental)
- `trigger.observer_approach_flight_initiation (`dist < flight_initiation_m` -> transition `idle` -> `alert_posture` -> `flee_or_takeoff`)`
- `trigger.dusk_dawn_diel_phase (crepuscular/diurnal clock + `.emf` irradiance -> switch roost/shelter vs. active foraging)`
- `trigger.water_or_canopy_affordance (riparian/branch target hit -> invoke IK perch/wade/swim)`
- `trigger.corridor_vehicle_headlamp (approaching vehicle cone -> hazard freeze/evade trigger)`

### Required Multi-Step Composable Macros (SHACL-Gated)
- `macro.forage_patch_cycle: navigate Funnel+ORCA to host plant -> play `forage` clip -> update EONT energy/hydration -> scan for predators`
- `macro.startle_and_retreat_to_refuge: play `alert` + `.qac` vocalization -> pathfind to nearest canopy/burrow refuge -> settle`

### Future Tiny-LLM (`.p64`) Preparation Contract *(Interface Prep Only — Model Weights Separate)*
- **EONT & AI Tool Projection:** Invoke `qualia.twin.evaluate_ethogram_and_entity_affordance` with `export_ai_tools: true` so every `AffordanceBinaryRecord` (`action_id`, preconditions, state deltas, `animation_clip_id`) exports a deterministic tool/macro descriptor.
- **Governed Token Decoding (`infer.decode.governed_token_step`):** Pin stable 64-bit `action_id` & `macro_id` symbols in `ontology/*.n3` so a future tiny `.p64` model (`infer.decode.governed_token_step`) selects only valid, grammar-constrained action/macro IDs — never raw joint floats.
- **Compact Observation Slot Summary:** Expose `summarize_observation(instance_state_64)` in `source/actuation.vibe` emitting <= 16 named semantic slots (< 128 tokens) for tiny-LLM context windows.
- **Closed-World SHACL + Deontic Firewall:** Gate every LLM-proposed trigger/macro through `shacl_credential_gate` + `deontic_govern` (`qualia-agency.shacl.ttl`) before `QualiaPortal` executes any `SKL2` motor or port mutation.

---

## 4. Required Updates Before Initial Release (`9` Items)

1. [ ] **[Structured Semantic Spatial & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42`)]** Seal anchored `GTOP` geometry-topology graph (`qualia.topology.harbour_gtop_geometry_graphs`, currently `GTOP=False`) + `RCC8`/situated spatial predicates (`qualia.q42.encode_spatial_predicates_and_situated_place_time`) encoding footprints, horizon/enclosure boundaries, clearance zones, NavMesh portals, and 3D socket anchors for deterministic VibeScript/SHACL scripting.
2. [ ] **[Online Botany & Biodiversity Dataset Ingestion (`taxon.q42`)]** Harvest & compile authoritative quantitative traits, phenology, and taxonomy from online datasets (`AusTraits` CC-BY 4.0 measured leaf/height/root/wood/fire traits, `APNI/APC`, `ALA Biocache`, `GBIF`, `WFO`, `Plant Ontology` `PO`/`FLOPO`) into `ontology/taxon.n3` + `traits-provenance.n3` -> `dist/taxon.q42` (backbone IRIs present: `True`, bookmarks pinned: `11`, cached ALA/GBIF JSON: `True`).
3. [ ] **[Runtime Scripting & Macros (`source/actuation.vibe`)]** Upgrade `actuation.vibe` (currently `substantive_curves`, `1660 B`) to implement `on_spawn`, `on_tick`, `on_trigger`, `on_macro`, and `summarize_observation` driving `SKL2` clips `['idle_respire_ear_scan', 'locomote_walk_hop_swim_2d_absm', 'forage_graze_dig']`.
4. [ ] **[Tiny-LLM (`.p64`) Readiness Contract]** Project `export_ai_tools: true` (`qualia.twin.evaluate_ethogram_and_entity_affordance`) + grammar-constrained `action_id`/`macro_id` lexicon and SHACL/deontic firewall hooks so a future tiny `.p64` model can safely trigger macros without re-authoring the asset.
5. [ ] **[10D Coordinates]** Add `coordinates_10d: [q, v, w, x, y, z, t, alpha, mu, sigma]` in `manifest.q42.yaml`.
6. [ ] **[Hierarchical Component/Organ BOM]** Populate `components:` (for `poiesis`) or `organs:`/`anatomical_parts:` (for `intenteco`) with distinct part DIDs (`REQ-MADE-001`).
7. [ ] **[Author SHACL Shapes (`shapes.shacl.ttl`)]** Add closed-world SHACL validation shapes (`ontology/shapes.shacl.ttl`) enforcing QUDT bounds, BOM/organ completeness, and deontic constraints.
8. [ ] **[QUDT Physical Quantities]** Annotate mass, dimensions, density, modulus, power, and flow rates with `http://qudt.org/schema/qudt/` units.
9. [ ] **[Sync Stale GitHub Repo]** Re-seal upgraded outputs and push `36` uncommitted/modified paths (including hashed `dist/lods/*.10d`) to `https://github.com/intenteco/wallabia-bicolor`.

## 5. Desirable / High-Grade Enhancements (`2` Items)

1. [ ] **[ShEx ShapeMap (`shapes.shex`)]** Add Stage-1 ShEx shapes (`ontology/shapes.shex`) for BioPortal/LOD `owl:Thing` pruning and `@<LoadedHmcPayload> OR @<WireframeStub>` streaming validation.
2. [ ] **[W3C Solid Exit Strategy Metadata]** Add W3C Solid Pod export mappings (`solid:TypeIndex`, `acp:AccessControl`, lossless `.q42` <-> `.ttl`/`.nq` roundtrip provenance) aligned with `lod-cloud/solid_exit_exporter.py`.

---

## 6. Morphisms Currently Invoked in Source `.vibe`

`hypermedia.acoustics.encode_aac`, `hypermedia.acoustics.filter_biquad`, `hypermedia.acoustics.mix_tracks`, `hypermedia.acoustics.synthesize_tone`, `hypermedia.electromagnetics.compile_emf`, `hypermedia.electromagnetics.render_spectral_slice`, `hypermedia.geodesy.compile_m64`, `hypermedia.kinetics.bind_skin_and_morphs`, `hypermedia.kinetics.compile_skl2_rig`, `hypermedia.kinetics.step_cartoon_kinetics`, `hypermedia.manifold.compile_10d_pbr`, `hypermedia.manifold.loft`, `hypermedia.manifold.simplify`, `hypermedia.manifold.sweep_assembly_profile`, `hypermedia.radiance.encode_rgba_png`, `hypermedia.surface.compile_bsdf_graph`, `hypermedia.surface.compute_mikktspace`, `hypermedia.surface.pack_pbr_set`, `hypermedia.surface.synthesize_maps`, `hypermedia.surface.unwrap_slim`, `qualia.manifold.compile_ssm1_and_eont_affordances`, `qualia.topology.harbour_gtop_geometry_graphs`
