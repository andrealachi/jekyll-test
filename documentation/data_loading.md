
# SOILWISE Soil GeoPackage Template — Data Loading & Modelling Guide

**Goal.** Provide a complete, deterministic **loading order** and **data entry rules** to populate the database that implements the INSPIRE Soil application schema. The guide covers the logical flow **Site → Plot → Profile → Elements**, the **Observed vs Derived** distinction, **Horizon vs Layer** behaviour, **classifications**, **associations**, **sampling**, and **STA2 (datastream/observation)** integration. References to the INSPIRE Technical Guidelines and Feature Concept Dictionary are provided as footnotes.[^1]



## 1) Concepts at a glance

### Observed vs Derived Soil Profile
- **Observed Soil Profile**: a soil profile **found at a specific location**, described from a trial pit or a borehole. 
- **Derived Soil Profile**: a **non point‑located** reference profile for a soil type in a wider area.

(See official INSPIRE definitions.)[^2][^3]

### Profile Element → Horizon vs Layer
- **Profile Element** is an abstract type grouping the vertical slices that compose a soil profile. It specialises into:
  - **Soil Horizon**: pedogenetically formed, relatively homogeneous layer, approximately parallel to the surface, recognised by morphological/analytical characteristics; 
  - **Soil Layer**: an **arbitrary** (often depth‑based) slice or a **grouping of horizons** for operational purposes, not necessarily matching pedogenic boundaries.  

(See official INSPIRE definitions.)[^4][^5]



## 2) Conventions & prerequisites

- **Authoritative source** for table structures, constraints, and triggers: the DDL shipped with this repository.
- **Code lists.** Values are validated via the `codelist` table. You **must preload** every collection you plan to use *before* you insert domain records (e.g., `SoilInvestigationPurposeValue`, `SoilPlotTypeValue`, `LayerTypeValue`, `EventProcessValue`, `EventEnvironmentValue`, `LayerGenesisProcessStateValue`, `LithologyValue`, FAO/WRB codelists, `wrbversion`, `Category`).
- **Temporal rules.** Many tables implement: `beginlifespanversion` defaulting to the current date and time on insert; `beginlifespanversion` auto‑update (triggers) upon relevant changes while the record is still active, with edits blocked when `endlifespanversion` lies in the past; `CHECK` constraints on `validfrom ≤ validto` and `beginlifespanversion ≤ endlifespanversion`.
- **GUIDs.** If `guid` is NULL on insert, the DB generates a UUIDv4‑like lowercase value; updates to `guid` are blocked by triggers. **Exceptions:** `observedproperty` and `observingprocedure` have no GUID triggers: their `guid` is a **URI** that you must supply (checked as a well‑formed URI).



## 3) Recommended loading order (deterministic)

1. **Lookups:** `codelist`, `unitofmeasure`  
2. **Spatial features:** `soilsite`  
3. **`soilplot`** (FK → `soilsite`)  
4. **`soilprofile`** — choose type via `isderived` (Observed or Derived)  
5. **`isderivedfrom`** — link Derived ↔ Observed profiles  
6. **`soilbody`**, then **`soilbody_geom`**  
7. **`derivedprofilepresenceinsoilbody`** — assign Derived profiles with shares (≤ 100 per soilbody)  
8. **`profileelement`** (then, for Horizons only: `faohorizonnotationtype`, `otherhorizonnotationtype` + `otherhorizon_profileelement`)  
9. **WRB qualifiers:** `wrbqualifiergrouptype`, then `wrbqualifiergroup_profile`  
10. **Sampling (optional):** `sample`, `sampler`, `sampling_procedure`, then `sampling` (located on a `soilplot` of type *Sample* or on a `profileelement` of an Observed profile)  
11. **STA2 master data:** `observedproperty`, `sensor`, `observingprocedure`, `obsprocedure_obsdproperty`, `obsprocedure_sensor` and, optionally, `thing`  
12. **`datastream`** — set the FOI (exactly one, which must already exist: e.g. a `sample` from step 10; a `soilderivedobject` must be loaded beforehand, see step 14); the optional `thing` must already exist  
13. **`observation`** — value‑level checks per `datastream.type`  
14. **(Optional)** `soilderivedobject`, then `soilderivedobject_geom`, and its relations: `isbasedonobservedsoilprofile`, `isbasedonsoilbody`, `isbasedonsoilderivedobject` (if a `soilderivedobject` is the FOI of a `datastream`, load it **before** step 12)

> **Why this order?** Each step unlocks the next (FKs and triggers). For instance: Plots need Sites; Observed Profiles need Plots; Derived–Observed links need both sides; Elements need Profiles; Samplings need Samples and either a Plot or an Element; Notations and WRB need both codelists and target types; Datastreams require master data and FOI; Observations require Datastreams and, for Category, a codespace collection.



## 4) Table‑specific rules (summary)

### 4.1 `soilsite` (POLYGON)
- **Required**: `geometry`, `soilinvestigationpurpose` ∈ `SoilInvestigationPurposeValue`.
- **Temporal checks** (`CHECK` constraints): `validfrom ≤ validto`; `beginlifespanversion ≤ endlifespanversion`.

### 4.2 `soilplot` (POINT)
- **Required**: `soilplotlocation`, `soilplottype` ∈ `SoilPlotTypeValue`.
- **FK**: `locatedon` → `soilsite.guid` (Site must exist first).
- A `soilplot` used by a `sampling` must keep `soilplottype` = *Sample* (trigger).

### 4.3 `soilprofile` (Observed vs Derived)
- **Type switch**: `isderived` → `0 = Observed`, `1 = Derived`.[^2][^3]
- **Observed (`isderived=0`)**: `location` **NOT NULL** and references **`soilplot.guid`**; `location` is **UNIQUE** (one observed profile per plot).
- **Derived (`isderived=1`)**: `location` **MUST be NULL** (non point‑located profile).
- **WRB pairing**: `wrbversion` ∈ `wrbversion` collection; `wrbreferencesoilgroup` must match the year‑specific collection coherent with `wrbversion` (INSPIRE/2014/2022); the two fields must be **both NULL or both set** (`CHECK`).
- **Temporal checks** as in §4.1.
- An Observed profile cannot be switched to Derived if one of its profile elements is referenced by a `sampling` (trigger).

### 4.4 `isderivedfrom` (Derived → Observed)
- `guid_base` → `soilprofile.guid` with `isderived=1`; `guid_related` → `soilprofile.guid` with `isderived=0`. Triggers enforce the profile types; a `UNIQUE` constraint prevents duplicate links.

### 4.5 `soilbody` & `soilbody_geom`
- Create `soilbody` first, then `soilbody_geom` (MULTIPOLYGON) referencing it.

### 4.6 `derivedprofilepresenceinsoilbody`
- `guid_soilprofile` must be **Derived**. 
- Sum of `lowervalue` for the same `guid_soilbody` must **not exceed 100.00** (trigger).
- The pair (`guid_soilbody`, `guid_soilprofile`) is **unique**, and `lowervalue ≤ uppervalue` when both are set (`CHECK`).

### 4.7 `profileelement` → Horizon vs Layer
- **Type switch**: `profileelementtype` → `0 = HORIZON`, `1 = LAYER`. (See INSPIRE definitions.)[^4][^5]
- **Depth integrity**: at least one of `…_uppervalue` / `…_lowervalue` must be set; if both are set, `uppervalue < lowervalue` (depth increases downward).
- **Parent**: `ispartof` → `soilprofile.guid`.

**Horizon (`profileelementtype=0`)**
- Layer‑specific fields **must be NULL**: `layertype`, `layerrocktype`, `layergenesisprocess`, `layergenesisenviroment`, `layergenesisprocessstate`.
- **Horizon notation enabled**: may link to `faohorizonnotationtype` (1:1) and to `otherhorizonnotationtype` via `otherhorizon_profileelement` (N:M). Triggers enforce that the target is a Horizon.

**Layer (`profileelementtype=1`)**
- Domain validations: 
  - `layertype` ∈ `LayerTypeValue`; `layerrocktype` ∈ `LithologyValue`; 
  - `layergenesisprocess` ∈ `EventProcessValue`; `layergenesisenviroment` ∈ `EventEnvironmentValue`; 
  - `layergenesisprocessstate` ∈ `LayerGenesisProcessStateValue`.
- **Geogenic guardrails**: when `layertype` ≠ geogenic, genesis‑related fields **must be NULL**. 
- **Horizon notation is not applicable** (triggers block it).

### 4.8 Horizon notation
- **`faohorizonnotationtype`** (1:1 to Horizon via `guid_profileelement`): FAO masters/subordinates/prime from their codelists; trigger ensures the PE is a Horizon.
- **`otherhorizonnotationtype`** + **`otherhorizon_profileelement`** (N:M): `horizonnotation` ∈ `OtherHorizonNotationTypeValue`; the same notation cannot be linked twice to the same profile element (`UNIQUE`).

### 4.9 WRB qualifiers
- **`wrbqualifiergrouptype`** (qualifier group library): 
  - `wrbversion` ∈ `wrbversion`; `qualifierplace` ∈ `WRBQualifierPlaceValue`; 
  - `wrbqualifier` and `wrbspecifier_1/_2` must come from year‑specific collections coherent with `wrbversion`.
  - Uniqueness: `(wrbversion, qualifierplace, wrbqualifier, wrbspecifier_1, wrbspecifier_2)`.
  - Logic: `_1` required if `_2` is set; `_1` and `_2` must differ.
- **`wrbqualifiergroup_profile`** (attach groups to profiles): version **match** (profile vs group) enforced; `qualifierposition` **unique** per `(soilprofile, qualifierplace)`.

### 4.10 Soilderivedobject and linkages
- **`soilderivedobject`** can represent thematic outputs (derived maps/envelopes); its geometry (MULTIPOLYGON) is stored in **`soilderivedobject_geom`**, to be loaded after it.
- **Associations**: 
  - `isbasedonobservedsoilprofile` (link to **Observed** profiles); 
  - `isbasedonsoilbody`; 
  - `isbasedonsoilderivedobject` (hierarchies of derived objects).

### 4.11 STA2 master data
- **`observedproperty`**: `guid` (a URI, supplied by the user); `name`; `definition` must be a well‑formed URI (checked). Optional JSON `properties`.
- **`sensor`**: `name`; if `metadata` is set, `encodingtype` must be `PDF` or `HTML`; otherwise both NULL.
- **`observingprocedure`**: `guid` (a URI, supplied by the user, NOT NULL); `name`; optional `definition` (well‑formed URI, checked).
- **`thing`** (optional): `name`; optional `definition` (well‑formed URI, checked); it is referenced by `datastream.guid_thing`.
- **N:M registries**: 
  - `obsprocedure_obsdproperty` (procedure ↔ property) — the pair is **required** if a procedure is set on a `datastream`;
  - `obsprocedure_sensor` (procedure ↔ sensor) — optional.

### 4.12 `datastream` (series definition & FOI)
- **Type & combinations**: `type ∈ {'Quantity','Category','Boolean','Count','Text'}` with table‑level checks:
  - **Quantity**: requires `code_unitofmeasure` and forbids `codespace`; `value_min` / `value_max` are optional;
  - **Category**: requires `codespace` (a well‑formed URI, present in `codelist` with `collection = 'Category'`) and forbids `code_unitofmeasure` and numeric bounds;
  - **Boolean / Text**: forbid `code_unitofmeasure`, `codespace` and numeric bounds;
  - **Count**: forbids `code_unitofmeasure` and `codespace`; `value_min` / `value_max` are optional and must be integer in value.
  When both bounds are set, `value_max ≥ value_min`. Value‑level rules apply at `observation` level (see below).
- **FOI multiplicity**: exactly **1** among `guid_soilsite`, `guid_soilprofile`, `guid_profileelement`, `guid_soilderivedobject`, `guid_sample`.
- **Thing**: `guid_thing` is **optional** and is a regular foreign key to `thing.guid`. No trigger resolves or creates the `thing` automatically: if you want to associate one, create it beforehand and set `guid_thing` explicitly.
- **Procedure**: if `guid_observingprocedure` is set, the pair (`guid_observingprocedure`, `guid_observedproperty`) must be registered in `obsprocedure_obsdproperty`.
- **Time windows**: `phenomenontime_start/_end` and `resulttime_start/_end` must be both NULL or both set (`phenomenontime_end ≥ phenomenontime_start`; `resulttime_end > resulttime_start`).

### 4.13 `observation` (values)
- **Uniqueness**: `(phenomenontime_start, guid_datastream)`.
- **Shape by `datastream.type`** (enforced by triggers):
  - **Quantity**: `result_real` only; apply numeric bounds if defined; 
  - **Category**: `result_text` only; must belong to `codelist.id` within the `codespace` collection;
  - **Boolean**: `result_boolean ∈ {0,1}` only; 
  - **Count**: `result_real` must be **integer in value**; obey numeric bounds if defined; 
  - **Text**: `result_text` only.
- **Datastream range maintenance**: `datastream.phenomenontime_*` is recalculated from member observations on insert/update/delete.



### 4.14 Sampling (`sample`, `sampler`, `sampling_procedure`, `sampling`)
- **`sample`**: optional `name`; optional depth range `sampledepthrange_uppervalue` / `sampledepthrange_lowervalue` (if both are set, `lowervalue > uppervalue`). A `sample` can be the FOI of a `datastream` (`guid_sample`).
- **`sampler`**, **`sampling_procedure`**: `name` (required); optional `definition`, `description` and JSON `properties`.
- **`sampling`**: requires `guid_sample`; `samplingtime` defaults to the current date and time; `guid_sampler` and `guid_sampling_procedure` are optional.
  - **Location**: exactly **one** between `locatedon` (→ `soilplot.guid`) and `guid_profileelement` (→ `profileelement.guid`) (`CHECK`);
  - `locatedon` must reference a `soilplot` with `soilplottype` = `http://inspire.ec.europa.eu/codelist/SoilPlotTypeValue/sample` (this value must be preloaded in `codelist`);
  - `guid_profileelement` must belong to an **Observed** soil profile (`isderived = 0`);
  - the same rules are also protected from the other side: the type of a sampled plot cannot be changed, an Observed profile with sampled elements cannot become Derived, and a sampled profile element cannot be moved to a Derived profile (triggers).



## 5) Troubleshooting checklist

- **Code list errors** → Preload the exact `collection` and `id` values referenced by the target column.
- **`soilprofile` rejects insert** → Check `isderived` vs `location` rule; verify WRB version/group pairing.
- **`derivedprofilepresenceinsoilbody` fails** → The sum of `lowervalue` for the same `soilbody` would exceed **100**.
- **`profileelement` fails** → Depth range order (`upper < lower`), Horizon/Layer field constraints, geogenic rule.
- **`wrbqualifiergroup_profile` fails** → `wrbversion` mismatch or duplicate `qualifierposition` for the same `qualifierplace`.
- **`datastream` fails** → FOI multiplicity (must be exactly 1); type/combination checks; required `(procedure, property)` pair.
- **`observation` fails** → Shape/type mismatch, bounds violation, or Category value not in the `codespace` collection.
- **`sampling` fails** → Exactly one of `locatedon` / `guid_profileelement` must be set; the plot must be of type *Sample*; the profile element must belong to an Observed profile.




[^1]: [**INSPIRE Technical Guidelines — Soil (2024, entry page)**](https://inspire-mif.github.io/technical-guidelines/data/so/)
[^2]: [**Observed**](https://inspire.ec.europa.eu/featureconcept/ObservedSoilProfile)  
[^3]: [**Derived**](https://inspire.ec.europa.eu/featureconcept/DerivedSoilProfile)
[^4]: [**Soil Horizon**](https://inspire.ec.europa.eu/featureconcept/SoilHorizon)  
[^5]: [**Soil Layer**](https://inspire.ec.europa.eu/featureconcept/SoilLayer)  