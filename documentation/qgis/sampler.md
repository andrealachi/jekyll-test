# Sampler Form

## Open
To open the Sampler custom forms, go to the Layers panel, right‑click the `sampler` layer, and choose **Open Attribute Table** from the context menu.

> [!TIP]
> For further information on the custom forms, consult the documents [Customized Attribute Forms in QGIS](./custom_form.md) and [Navigating GeoPackage Tables via Forms](./navigating_via_form.md)  

## Edit

A Sampler does not contain any geometry. To enable editing through forms, follow the instructions provided in the document [Editing Records Through a QGIS Form](./edit_form.md).

A **Sampler** describes the device, tool, organisation or agent used to obtain a sample. Samplers are reference records: create each Sampler once, and then select it in the [Sampling](./sampling.md) form.

### REQUIRED fields
- `id`: primary key (auto-incrementing)
- `Name`: TEXT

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

### Sampler Group
<!-- IMAGE PLACEHOLDER: screenshot of the Sampler form showing the Sampler group (Name, Definition, Description, Properties) -->
<p>
  <a href="../assets/sampler_01.webp" target="_blank">
    <img src="../assets/sampler_01.webp"
         alt="Fig.1" align="left" width="500">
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
For an  overview of the **attributes used in the custom form**, refer to the sampler table  [documentation](../tables/sampler.md). It provides the key definitions and data types needed to correctly interpret the fields and configure the form within the data model.

## Save

For a more comprehensive overview of form‑saving workflows, refer to the detailed documentation in [Saving Edits in QGIS Forms](./save_form.md).
