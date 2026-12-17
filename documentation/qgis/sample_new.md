# Sample, Sampling, Sampler and Sampling Procedure Forms

This document describes the four tables of the GeoPackage that are used to record **samples** and **how, when and where they were taken**:

| Table | Role | Geometry |
|-------|------|----------|
| `sample` | The material specimen that is collected and then described or analysed | No |
| `sampling` | The act of taking a Sample: links the Sample to a time, to a location, and (optionally) to a Sampler and a Sampling Procedure | No |
| `sampler` | Reference record: the device, tool, organisation or agent used to obtain a sample | No |
| `sampling_procedure` | Reference record: the method used to obtain a sample | No |

**How the tables are related**

- **Sampler** and **Sampling Procedure** are reference records: create each of them once, then select them in the Sampling form.
- **Sample** is the specimen itself and carries no information on time and place.
- **Sampling** is the hub of the model: each Sampling refers to **one Sample** (mandatory), to **one location** (a Soil Plot of type *Sample* **or** a Profile Element of an observed Soil Profile), and optionally to one Sampler and one Sampling Procedure.

Suggested order of data entry:

1. [Sampler](#sampler-form) and [Sampling Procedure](#sampling-procedure-form) (only if you want to specify them);
2. [Sample](#sample-form);
3. [Sampling](#sampling-form), which links all the previous records to the location.

<!-- IMAGE PLACEHOLDER: diagram of the relations between Sample, Sampling, Sampler, Sampling Procedure, Soil Plot and Profile Element -->
<p>
  <a href="../assets/sample_relations.webp" target="_blank">
    <img src="../assets/sample_relations.webp"
         alt="Fig.1" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

## Open
To open the custom forms, go to the Layers panel, right‑click the relevant layer, and choose **Open Attribute Table** from the context menu:

| Form | Layer |
|------|-------|
| Sample | `sample` |
| Sampling | `sampling` |
| Sampler | `sampler` |
| Sampling Procedure | `sampling_procedure` |

> [!TIP]
> For further information on the custom forms, consult the documents [Customized Attribute Forms in QGIS](./custom_form.md) and [Navigating GeoPackage Tables via Forms](./navigating_via_form.md)  

## Edit

None of these tables contains any geometry. To enable editing through forms, follow the instructions provided in the document [Editing Records Through a QGIS Form](./edit_form.md).

### ID Group
The ID group is **identical in all four forms**.

<p>
  <a href="../assets/group_id.webp" target="_blank">
    <img src="../assets/group_id.webp"
         alt="Fig.2" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`id`** - Primary **AUTO_INCREMENT INTEGER PRIMARY KEY**; it’s the required identifier for GeoPackage tables and is assigned automatically on insert.

- **`guid`** - **Global identifier** in UUID format, stored as text. The field is **optional**. It's **automatically managed via triggers**.

> [!IMPORTANT]
> On opening, the **ID** group is collapsed: there is no need for manual editing, as **both fields are system‑managed** (the `id` by the SQLite engine and the `guid` by triggers), reducing errors and ensuring identifier consistency over time.

---

## Sample Form

A **Sample** describes the material specimen that is collected and then described or analysed. The time and the place in which the sample was taken are recorded in the [Sampling](#sampling-form) form, which links the Sample to a Soil Plot or to a Profile Element.

### REQUIRED fields
- `id`: primary key (auto-incrementing)

> [!NOTE]
> All the other fields of the Sample form are optional.

### Sample Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sample form showing the Sample group (Name, Sample depth range upper/lower value, Properties) -->
<p>
  <a href="../assets/sample_01.webp" target="_blank">
    <img src="../assets/sample_01.webp"
         alt="Fig.3" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`Name`** — optional; label of the Sample, commonly a descriptive name.
- **`Sample depth range - upper value`** (`sampledepthrange_uppervalue`) — optional integer; upper limit of the depth range from which the sample was taken.
- **`Sample depth range - lower value`** (`sampledepthrange_lowervalue`) — optional integer; lower limit of the depth range from which the sample was taken.
- **`Properties`** — optional; JSON object containing user-annotated properties as key-value pairs.

> [!IMPORTANT]
> Both depth values are optional, and either of them can be left empty. When **both** are filled in, the lower value must be **greater than** the upper value (depth increases downward): otherwise the database rejects the record.

### Editing Child Elements in QGIS Forms
Editing child elements directly within a parent form keeps users in context and guarantees referential integrity through predefined relations. In your GeoPackage, the rules that link a Sample to the place where it was taken are validated by the database, so capturing the Sampling records inside the Sample form closely aligns the interface with the database constraints.

### Sub Form Sampling
<!-- IMAGE PLACEHOLDER: screenshot of the Sampling child list inside the Sample form, with the three child-layer buttons annotated 1, 2, 3 -->
<p>
  <a href="../assets/sample_sub_sampling.webp" target="_blank">
    <img src="../assets/sample_sub_sampling.webp"
         alt="Fig.4" align="left" width="500">
  </a>
Use the following buttons to manage the child layer during data editing:<br>
<br>
<strong>Toggle editing mode for child layer</strong> ① enables editing on the related (child) layer embedded in the form.<br>
<br>
<strong>Save child layer edit</strong> ② commits the pending edits for the child layer to the GeoPackage.<br>
<br>
<strong>Add child feature</strong> ③ creates a new Sampling record pre‑linked to the current Sample (the <code>guid_sample</code> relation field is auto‑populated).
</p>
<br clear="all"><br>

**Purpose**: records how, when and where the sample was taken (sampling time, sampler, sampling procedure and location).

**DB enforcement**: each Sampling refers to one Sample (`guid_sample`, mandatory) and to **exactly one** location, either a Soil Plot of type *Sample* or a Profile Element of an observed profile; triggers reject any other combination.

**Form hint**: expose this as a child list on the Sample form; use Add child feature to create the Sampling records of the sample, and Save child layer edit to commit.

### Constraints
- **CHECK**: if both `sampledepthrange_uppervalue` and `sampledepthrange_lowervalue` are provided, `sampledepthrange_lowervalue > sampledepthrange_uppervalue`.
- **GUID**: `guid` is **unique**; it is auto-generated on INSERT when it is NULL or empty, and any attempt to change it afterwards is aborted (`Cannot update guid column.`).
- **Delete rule**: deleting a Sample also deletes the Sampling records that refer to it and the Datastreams that have the Sample as Feature of Interest (and, through them, their Observations).

### Datastream Relationship
A Sample can be the **Feature of Interest** of a SensorThings **Datastream** (field `guid_sample` of the Datastream table). You can add further domain‑specific properties in an STA2‑compatible way by correctly populating the [Datastream](./datastream.md) and [Observation](./observation.md) tables. 

In practice, Datastream holds the series‑level context of the time series, while each Observation record carries the measurement‑level details, reflecting the SensorThings data model in which every observation is organized under a datastream.

### Attribute Reference
For an overview of the **attributes used in the custom form**, refer to the sample table [documentation](../tables/sample.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

---

## Sampling Form

A **Sampling** links a Sample to the time and to the place in which it was taken and, optionally, to the Sampler and to the Sampling Procedure that were used.

Before creating a Sampling, make sure that the following records already exist:

- the **Sample** (see the [Sample](#sample-form) form);
- the **Sampler** and the **Sampling Procedure**, only if you want to specify them (both are optional);
- the **location**: either a **Soil Plot** whose Soil Plot Type is *Sample* (see the [Soil Plot](./soilplot.md) form), or a **Profile Element** that belongs to an observed Soil Profile.

### REQUIRED fields
- `id`: primary key (auto-incrementing)
- `Sample`: TEXT (guid of an existing Sample)
- `Sampling Time`: DATETIME (default: now)
- `Soil Plot` **or** `Profile Element`: exactly one of the two

### Location of the Sampling: Soil Plot or Profile Element

Every Sampling must be located **either on a Soil Plot or on a Profile Element, never on both and never on neither**. The choice depends on where the sample was taken.

<!-- IMAGE PLACEHOLDER: screenshot of the Sampling form showing the two location fields; annotate 1 = Soil Plot (locatedon), 2 = Profile Element (guid_profileelement) -->
<p>
  <a href="../assets/sampling_location.webp" target="_blank">
    <img src="../assets/sampling_location.webp"
         alt="Fig.5" align="left" width="500">
  </a>
The form offers two alternative location fields: <strong>Soil Plot</strong> ① and <strong>Profile Element</strong> ②.<br>
<br>
Fill in <strong>only one</strong> of them and leave the other one empty.
</p>
<br clear="all"><br>

#### `Soil Plot` → sample taken at a plot

Select the Soil Plot (field `locatedon`, which refers to `soilplot.guid`).

The Soil Plot **must be of type "Sample"** (Soil Plot Type = *Sample*). Any other type is rejected by the database: if the sample was taken on a layer or a horizon of a profile, link the Sampling to the Profile Element instead.

#### `Profile Element` → sample taken on a layer or horizon

Select the Profile Element (field `guid_profileelement`, which refers to `profileelement.guid`).

The Profile Element **must belong to an observed Soil Profile** (`isderived = 0`). Derived profiles are not point‑located and cannot be sampled.

> [!IMPORTANT]
> The rules are enforced in both directions. Once a Soil Plot is used by a Sampling, its type cannot be changed to anything other than *Sample*; an observed Soil Profile cannot be changed to derived while a Sampling refers to one of its Profile Elements; and a sampled Profile Element cannot be moved to a derived profile.

### Sampling Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sampling form showing the Sampling group (Sample, Sampling Time, Sampler, Sampling Procedure, Properties) -->
<p>
  <a href="../assets/sampling_01.webp" target="_blank">
    <img src="../assets/sampling_01.webp"
         alt="Fig.6" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`Sample`** (`guid_sample`) — **required**; the Sample that was taken. Select it from the existing Samples.
- **`Sampling Time`** (`samplingtime`) — **required**; date and time of the sampling. If it is not specified, the current date and time (UTC) is used.
- **`Sampler`** (`guid_sampler`) — optional; the Sampler used to take the sample.
- **`Sampling Procedure`** (`guid_sampling_procedure`) — optional; the Sampling Procedure followed.
- **`Properties`** — optional; JSON object containing user-annotated properties as key-value pairs.

> [!IMPORTANT]
> Only the **Sample** and the **location** (Soil Plot or Profile Element) are essential to describe a Sampling. Specifying the Sampler and the Sampling Procedure is optional but recommended, because it documents how the sample was obtained.

### Constraints
- **Required**: `guid_sample` and `samplingtime` must not be NULL.
- **CHECK**: exactly one of `locatedon` and `guid_profileelement` must be provided (both filled in, or both empty, is rejected).
- **Soil Plot type** (BEFORE INSERT / BEFORE UPDATE OF `locatedon`): the linked Soil Plot must have `soilplottype` = `http://inspire.ec.europa.eu/codelist/SoilPlotTypeValue/sample`. Otherwise the operation is aborted with: `The linked SoilPlot must be of type "Sample". Otherwise, link the Sample to the corresponding layer or horizon in the SoilProfile.`
- **Observed profile** (BEFORE INSERT / BEFORE UPDATE OF `guid_profileelement`): the linked Profile Element must belong to an observed Soil Profile (`isderived = 0`). Otherwise the operation is aborted with: `Table sampling: the selected ProfileElement must belong to an Observed SoilProfile (isderived = 0).`
- **Protection of used records** (BEFORE UPDATE, on the related tables):
  - `soilplot`: the type of a Soil Plot used by a Sampling cannot be changed (`Cannot change SoilPlot type: the SoilPlot is used as the location of one or more Sampling records.`);
  - `soilprofile`: an observed profile cannot be changed to derived if one of its Profile Elements is referenced by a Sampling (`Table soilprofile: this profile cannot be changed to Derived because one or more of its ProfileElements are referenced by Sampling.`);
  - `profileelement`: a Profile Element referenced by a Sampling can belong only to an observed profile (`Table profileelement: a ProfileElement referenced by Sampling can belong only to an Observed SoilProfile.`).
- **GUID**: `guid` is **unique**; it is auto-generated on INSERT when it is NULL or empty, and any attempt to change it afterwards is aborted (`Cannot update guid column.`).
- **Delete rule**: deleting the Sample, the Sampler, the Sampling Procedure, the Soil Plot or the Profile Element referenced by a Sampling also deletes that Sampling record (foreign keys with ON DELETE CASCADE).

### Attribute Reference
For an overview of the **attributes used in the custom form**, refer to the sampling table [documentation](../tables/sampling.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

---

## Sampler Form

A **Sampler** describes the device, tool, organisation or agent used to obtain a sample. Samplers are reference records: create each Sampler once, and then select it in the [Sampling](#sampling-form) form.

### REQUIRED fields
- `id`: primary key (auto-incrementing)
- `Name`: TEXT

### Sampler Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sampler form showing the Sampler group (Name, Definition, Description, Properties) -->
<p>
  <a href="../assets/sampler_01.webp" target="_blank">
    <img src="../assets/sampler_01.webp"
         alt="Fig.7" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`Name`** — **required**; label of the Sampler, commonly a descriptive name.
- **`Definition`** — optional; URI linking the Sampler to an external definition. Dereferencing the URI should return a representation of the definition of the Sampler.
- **`Description`** — optional; free-text description of the Sampler.
- **`Properties`** — optional; JSON object containing user-annotated properties as key-value pairs.

> [!IMPORTANT]
> Only **Name** is mandatory. Filling in the `Definition` with a persistent URI is recommended, because it allows the Sampler to be identified unambiguously outside the GeoPackage.

### Related Records
> [!WARNING]
> A Sampler can be selected in many Sampling records. The relation is defined with **ON DELETE CASCADE**: **deleting a Sampler also deletes all the Sampling records that refer to it**. Check the related records before deleting.

### Constraints
- **Required**: `name` must not be NULL.
- **GUID**: `guid` is **unique**; it is auto-generated on INSERT when it is NULL or empty, and any attempt to change it afterwards is aborted (`Cannot update guid column.`).
- **Delete rule**: deleting a Sampler deletes the Sampling records that use it (foreign key `sampling.guid_sampler` with ON DELETE CASCADE).

### Attribute Reference
For an overview of the **attributes used in the custom form**, refer to the sampler table [documentation](../tables/sampler.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

---

## Sampling Procedure Form

A **Sampling Procedure** describes the method used to obtain a sample, that is how the sampling is carried out. Sampling Procedures are reference records: create each Sampling Procedure once, and then select it in the [Sampling](#sampling-form) form.

### REQUIRED fields
- `id`: primary key (auto-incrementing)
- `Name`: TEXT

### Sampling Procedure Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sampling Procedure form showing the Sampling Procedure group (Name, Definition, Description, Properties) -->
<p>
  <a href="../assets/sampling_procedure_01.webp" target="_blank">
    <img src="../assets/sampling_procedure_01.webp"
         alt="Fig.8" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`Name`** — **required**; label of the Sampling Procedure, commonly a descriptive name.
- **`Definition`** — optional; URI linking the Sampling Procedure to an external definition. Dereferencing the URI should return a representation of the definition of the Sampling Procedure.
- **`Description`** — optional; free-text description of the Sampling Procedure.
- **`Properties`** — optional; JSON object containing user-annotated properties as key-value pairs.

> [!IMPORTANT]
> Only **Name** is mandatory. Filling in the `Definition` with a persistent URI is recommended, because it allows the Sampling Procedure to be identified unambiguously outside the GeoPackage.

### Related Records
> [!WARNING]
> A Sampling Procedure can be selected in many Sampling records. The relation is defined with **ON DELETE CASCADE**: **deleting a Sampling Procedure also deletes all the Sampling records that refer to it**. Check the related records before deleting.

### Constraints
- **Required**: `name` must not be NULL.
- **GUID**: `guid` is **unique**; it is auto-generated on INSERT when it is NULL or empty, and any attempt to change it afterwards is aborted (`Cannot update guid column.`).
- **Delete rule**: deleting a Sampling Procedure deletes the Sampling records that use it (foreign key `sampling.guid_sampling_procedure` with ON DELETE CASCADE).

### Attribute Reference
For an overview of the **attributes used in the custom form**, refer to the sampling_procedure table [documentation](../tables/sampling_procedure.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

---

## Save

For a more comprehensive overview of form‑saving workflows, refer to the detailed documentation in [Saving Edits in QGIS Forms](./save_form.md).
