# Sampling Form

## Open
To open the Sampling custom forms, go to the Layers panel, right‑click the `sampling` layer, and choose **Open Attribute Table** from the context menu.

> [!TIP]
> For further information on the custom forms, consult the documents [Customized Attribute Forms in QGIS](./custom_form.md) and [Navigating GeoPackage Tables via Forms](./navigating_via_form.md)  

## Edit

A Sampling does not contain any geometry. To enable editing through forms, follow the instructions provided in the document [Editing Records Through a QGIS Form](./edit_form.md).

A **Sampling** links a Sample to the time and to the place in which it was taken and, optionally, to the Sampler and to the Sampling Procedure that were used.

Before creating a Sampling, make sure that the following records already exist:

- the **Sample** (see the [Sample](./sample.md) form);
- the **Sampler** and the **Sampling Procedure**, only if you want to specify them (both are optional);
- the **location**: either a **Soil Plot** whose Soil Plot Type is *Sample* (see the [Soil Plot](./soilplot.md) form), or a **Profile Element** that belongs to an observed Soil Profile.

### REQUIRED fields
- `id`: primary key (auto-incrementing)
- `Sample`: TEXT (guid of an existing Sample)
- `Sampling Time`: DATETIME (default: now)
- `Soil Plot` **or** `Profile Element`: exactly one of the two

### ID Group
<p>
  <a href="../assets/group_id.webp" target="_blank">
    <img src="../assets/group_id.webp"
         alt="Fig.1" align="left" width="500">
  </a>
</p>
<br clear="all"><br>

#### Fields

- **`id`** - Primary **AUTO_INCREMENT INTEGER PRIMARY KEY**; it’s the required identifier for GeoPackage tables and is assigned automatically on insert.

- **`guid`** - **Global identifier** in UUID format, stored as text. The field is **optional**. It's **automatically managed via triggers**.

> [!IMPORTANT]
> On opening, the **ID** group is collapsed: there is no need for manual editing, as **both fields are system‑managed** (the `id` by the SQLite engine and the `guid` by triggers), reducing errors and ensuring identifier consistency over time.

### Location of the Sampling: Soil Plot or Profile Element

Every Sampling must be located **either on a Soil Plot or on a Profile Element, never on both and never on neither**. The choice depends on where the sample was taken.

<!-- IMAGE PLACEHOLDER: screenshot of the Sampling form showing the two location fields; annotate 1 = Soil Plot (locatedon), 2 = Profile Element (guid_profileelement) -->
<p>
  <a href="../assets/sampling_location.webp" target="_blank">
    <img src="../assets/sampling_location.webp"
         alt="Fig.1" align="left" width="500">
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
         alt="Fig.1" align="left" width="500">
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
For an  overview of the **attributes used in the custom form**, refer to the sampling table  [documentation](../tables/sampling.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

## Save

For a more comprehensive overview of form‑saving workflows, refer to the detailed documentation in [Saving Edits in QGIS Forms](./save_form.md).
