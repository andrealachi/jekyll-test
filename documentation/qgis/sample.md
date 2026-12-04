# Sample Form

## Open
To open the Sample custom forms, go to the Layers panel, right‑click the `sample` layer, and choose **Open Attribute Table** from the context menu.

> [!TIP]
> For further information on the custom forms, consult the documents [Customized Attribute Forms in QGIS](./custom_form.md) and [Navigating GeoPackage Tables via Forms](./navigating_via_form.md)  

## Edit

A Sample does not contain any geometry. To enable editing through forms, follow the instructions provided in the document [Editing Records Through a QGIS Form](./edit_form.md).

A **Sample** describes the material specimen that is collected and then described or analysed. The time and the place in which the sample was taken are recorded in the [Sampling](./sampling.md) form, which links the Sample to a Soil Plot or to a Profile Element.

### REQUIRED fields
- `id`: primary key (auto-incrementing)

> [!NOTE]
> All the other fields of the Sample form are optional.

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

### Sample Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sample form showing the Sample group (Name, Sample depth range upper/lower value, Properties) -->
<p>
  <a href="../assets/sample_01.webp" target="_blank">
    <img src="../assets/sample_01.webp"
         alt="Fig.1" align="left" width="500">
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
         alt="Fig.1" align="left" width="500">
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

### Attribute Reference
For an  overview of the **attributes used in the custom form**, refer to the sample table  [documentation](../tables/sample.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

## Datastream Relationship
A Sample can be the **Feature of Interest** of a SensorThings **Datastream** (field `guid_sample` of the Datastream table). You can add further domain‑specific properties in an STA2‑compatible way by correctly populating the [Datastream](./datastream.md) and [Observation](./observation.md) tables. 

In practice, Datastream holds the series‑level context of the time series, while each Observation record carries the measurement‑level details, reflecting the SensorThings data model in which every observation is organized under a datastream.

## Save

For a more comprehensive overview of form‑saving workflows, refer to the detailed documentation in [Saving Edits in QGIS Forms](./save_form.md).
