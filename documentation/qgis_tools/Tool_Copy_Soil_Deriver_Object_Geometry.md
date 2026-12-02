# Exporting SoilDerivedObjects by Geometry Layer

## Purpose of the Tool

>The **Export SoilDerivedObject by geometry layer** tool copies a selected spatial subset of the SoilWise data model from one GeoPackage to another.
>
>The geometry layer is used as the only selection filter. For each non-empty geometry linked through the `guid_soilderivedobject` field, the tool identifies the corresponding Soil Derived Object and copies the related records to an existing target GeoPackage.

The tool automatically performs the main required operations:

- reads the selected geometry layer from the source GeoPackage;
- identifies the linked Soil Derived Objects;
- copies the selected `soilderivedobject` records;
- copies the Datastreams linked to those Soil Derived Objects;
- copies the Observations belonging to the selected Datastreams;
- copies the records required by the Datastream foreign keys;
- copies valid optional relationships when the related records are already available in the target GeoPackage;
- recreates the selected geometry layer in the target GeoPackage;
- transforms geometries to EPSG:3035 when necessary;
- reports the number of records copied.

> [!NOTE]
>The target GeoPackage must already contain the non-spatial SoilWise database structure. The tool does not create a complete SoilWise GeoPackage from an empty file.

## Adding the Script to the QGIS Toolbox

### Save the Script on Your Computer

Copy the following file:

`create_sdo_geometry_layer.py`

into a permanent folder on your computer.

> [!NOTE]
> It is recommended to create a dedicated folder for QGIS scripts, for example:`C:\QGIS_Scripts` or: `Documents\QGIS\Scripts`.
> 
> Do not leave the script in the Downloads folder, a temporary folder, or as an email attachment.

> [!WARNING]
> The script must retain the `.py` file extension.

### Open the Processing Toolbox

Start QGIS and open the SoilWise project.

From the main menu, select:

**Processing → Toolbox**

In some QGIS configurations, the Toolbox may already be visible in the right-hand panel.

> [!IMPORTANT]
> If the **Processing** menu is not available, make sure that the main Processing plugin is enabled:
>
>1. Open **Plugins → Manage and Install Plugins**.
>2. Select the **Installed** tab.
>3. Search for **Processing**.
>4. Make sure that it is enabled.

### Add the Script to QGIS
A button for managing Python scripts is available at the top of the Processing Toolbox.

<p>
  <a href="../assets/script_01.webp" target="_blank">
    <img src="../assets/script_01.webp"
         alt="Fig.1" align="left" width="500">
  </a>
① Open the <strong>Processing Toolbox</strong>.<br>
② Click the <strong>Scripts</strong> button in the Toolbox toolbar.<br>
③ Select <strong>Add Script to Toolbox</strong>.<br>
<br>
Locate the `create_sdo_geometry_layer.py` file.<br>
Select the file and confirm.<br>
<br>
④ Once added, the tool should appear in the following Toolbox group:<br>
<strong>SoilWise Geopackage Tools</strong>
</p>
<br clear="all"><br>

> [!NOTE]
>You only need to add the script once. QGIS will store it and keep it available in the Processing Toolbox for future use.

> [!WARNING]
>**Backup Recommendation**
> 
> Before running the tool, create a **backup copy of the target GeoPackage**.
> The geometry layer having the selected name is created or overwritten in the target. A backup allows the previous version to be restored if the wrong layer name or input file is selected.

## Running the Tool

### Start the Tool

In the Processing Toolbox:

1. Expand the **SoilWise Geopackage Tools** group.
2. Double-click **Export SoilDerivedObject by geometry layer**.

The tool dialog will open.

Follow these steps to copy a geometry layer:

<p>
  <a href="../assets/script_sdo_c.webp" target="_blank">
    <img src="../assets/script_sdo_c.webp"
         alt="Fig.1" align="left" width="500">
  </a>

① <strong>Select the Source GeoPackage</strong> <br>
   Select the GeoPackage containing the geometry layer, the associated Soil Derived Objects and the related SoilWise records.<br>

② <strong>Select the Target GeoPackage</strong> <br> 
   Select the GeoPackage with an existing SoilWise schema that will receive the copied records. The source and target GeoPackages must be different files.<br>

③ <strong>Enter the Geometry Table Name</strong>  <br>
   Enter the geometry table name exactly as it is stored in the source GeoPackage. Use the physical table name, not a different display name assigned in the QGIS Layers panel.<br>

④ <strong>Select the Geometry Type</strong>  <br>
   Select the geometry type that matches the specified source layer. If the selected type does not match the layer, the process will stop without modifying the target GeoPackage.<br>

⑤ <strong>Run the Process</strong> <br>
   Click **Run** to copy the geometry layer and all its related records to the target GeoPackage.<br>

⑥ <strong>Get help</strong><br>
Additional help is available to assist the user in using the script.<br>
</p>
<br clear="all"><br>


## Content Copied to the Target GeoPackage

### SoilDerivedObjects

The selected records are copied from the `soilderivedobject` table first.

This first step is necessary because the geometry layer and other tables may contain references to these parent records.

If one or more required Soil Derived Objects cannot be copied, the tool stops and reports the missing identifiers.

### Datastreams

The tool copies the Datastreams whose `guid_soilderivedobject` field refers to one of the selected Soil Derived Objects.

Before copying them, it also attempts to copy records from other tables required by their foreign keys. This helps preserve valid relationships in the target GeoPackage.

### Observations

The tool copies the Observations belonging to the selected Datastreams.

Observations unrelated to those Datastreams are not copied.

### Optional Relationships

The tool processes the following optional relationship tables when they are available:

- `isbasedonobservedsoilprofile`;
- `isbasedonsoilbody`;
- `isbasedonsoilderivedobject`.

These relationship rows are copied only when the records they refer to are already available in the target GeoPackage.

This prevents the creation of broken relationships.

For example, a relationship to a Soil Body is copied only if that Soil Body already exists in the target GeoPackage.

### Geometry Layer

After copying the parent and related records, the tool creates the selected geometry layer in the target GeoPackage.

The output layer:

- keeps the same name as the source geometry table;
- preserves the source attribute fields and their order;
- excludes a field named `fid`;
- contains only the valid geometries used for the selection;
- is written using EPSG:3035;
- is transformed to EPSG:3035 if the source layer uses a different coordinate reference system.

> [!WARNING]
> If a layer with the same name already exists in the target GeoPackage, that layer is overwritten. The rest of the GeoPackage is not replaced.


## Processing Results

At the end of the process, QGIS reports the number of copied records for:

- **Copied SoilDerivedObjects**;
- **Copied geometries**;
- **Copied Datastreams**;
- **Copied Observations**;
- **Copied relationships**.

A value of zero is not necessarily an error. For example, the selected Soil Derived Objects may have no Datastreams, no Observations, or no optional relationships.

Records that already exist in the target are ignored rather than duplicated. Therefore, the reported number represents newly inserted records, not the total number available after the export.


> [!WARNING]
> **Do Not Use the Same File as Source and Target**
>
> The source and target GeoPackages must be different files.
> The tool rejects an operation in which the same GeoPackage is selected for both parameters.

> [!WARNING]
> **Use the Exact Geometry Table Name**
>
> The value entered in **Geometry table name** must match the table stored in the source GeoPackage.
> If the table does not exist, the tool stops without copying records.

> [!WARNING]
> **Select the Correct Geometry Type**
>
> The selected type must match the source layer.
 >For example, selecting **Polygon** for a **MultiPolygon** source layer causes the tool to stop before modifying the target.

> [!WARNING]
> **Existing Geometry Layers Are Overwritten**
>
> If the target GeoPackage already contains a geometry layer with the selected name, that layer is replaced.
 >Create a backup if the existing layer contains information that must be retained.

> [!WARNING]
> **The Target Must Already Contain the SoilWise Schema**
>
> The tool does not create missing non-spatial SoilWise tables.
> If a destination table is absent, its records cannot be copied. Use a target GeoPackage created from the correct SoilWise database structure.

> [!WARNING]
> **Existing Records Are Not Updated**
>
> The tool uses the existing identifiers to prevent duplicate insertion.
> If a record is already present in the target, it is ignored rather than updated with values from the source. The tool is therefore intended for selective transfer, not for synchronising modifications between two existing copies.

> [!WARNING]
> **Optional Relationships Depend on Existing Target Records**
>
> Relationships to observed Soil Profiles, Soil Bodies or other Soil Derived Objects are copied only when both sides of the relationship can be resolved in the target.
> A relationship may therefore be omitted even though it exists in the source.

> [!WARNING]
> **Do Not Interrupt the Process**
>
> Avoid closing QGIS, disconnecting the storage device or modifying either GeoPackage while the tool is running.
> Wait until Processing reports that the operation has completed.

## Summary

The **Export SoilDerivedObject by geometry layer** tool performs a selective export from one SoilWise GeoPackage to another using a geometry layer as the selection filter.

In a single operation, it:

- identifies Soil Derived Objects from valid geometries;
- copies the related `soilderivedobject` records;
- copies linked Datastreams;
- copies their Observations;
- copies required foreign-key parent records;
- copies valid optional relationship rows;
- recreates or overwrites the selected geometry layer in the target;
- excludes the `fid` attribute;
- writes geometries in EPSG:3035;
- reports the number of newly copied records.

The tool is designed for controlled transfer between two different GeoPackages. The target must already contain the SoilWise schema, and a backup is recommended before overwriting an existing geometry layer.
