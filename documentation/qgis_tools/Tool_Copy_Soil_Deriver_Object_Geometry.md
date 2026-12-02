# Exporting SoilDerivedObjects by Geometry Layer

## Purpose of the Tool

The **Export SoilDerivedObject by geometry layer** tool copies a selected spatial subset of the SoilWise data model from one GeoPackage to another.

The geometry layer is used as the only selection filter. For each non-empty geometry linked through the `guid_soilderivedobject` field, the tool identifies the corresponding Soil Derived Object and copies the related records to an existing target GeoPackage.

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
① <strong>Enter the layer name</strong><br>  
   Enter a clear name for the new geometry layer, preferably using lowercase letters and underscores instead of spaces.<br>
<br>
② <strong>Run the script</strong> <br> 
   Click **Run** and wait for the process to finish. Check that no error messages are displayed.<br>
<br>
③ <strong>Get help</strong>
Additional help is available to assist the user in using the script.<br>
</p>
<br clear="all"><br>

### Run the Process

After completing all parameters:

1. Click **Run**.
2. Wait for the process to finish.
3. Read the messages displayed in the Processing dialog.
4. Check the final record counts.
5. Close the tool dialog when processing is complete.

## How Records Are Selected

The geometry layer is the starting point for the entire export.

The tool examines all its features and selects only those that:

- have a valid, non-empty geometry;
- contain a value in `guid_soilderivedobject`.

The values contained in `guid_soilderivedobject` identify the Soil Derived Objects to transfer.

Features with an empty geometry or without a linked Soil Derived Object are ignored.

If no valid geometry is found, the tool stops without performing the export.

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

If a layer with the same name already exists in the target GeoPackage, that layer is overwritten. The rest of the GeoPackage is not replaced.

## Content Not Copied

The tool deliberately does not copy the following content:

- Derived Soil Profiles;
- Profile Elements;
- Samples;
- Sampling records;
- `derivedprofilepresenceinsoilbody` relationships.

If these records are required in the target GeoPackage, they must be handled through a separate workflow.

## Processing Results

At the end of the process, QGIS reports the number of copied records for:

- **Copied SoilDerivedObjects**;
- **Copied geometries**;
- **Copied Datastreams**;
- **Copied Observations**;
- **Copied relationships**.

A value of zero is not necessarily an error. For example, the selected Soil Derived Objects may have no Datastreams, no Observations, or no optional relationships.

Records that already exist in the target are ignored rather than duplicated. Therefore, the reported number represents newly inserted records, not the total number available after the export.

## Checks Recommended After the Export

After the tool finishes:

1. Open the target GeoPackage in QGIS.
2. Check that the geometry layer is present.
3. Verify that the expected number of geometries has been copied.
4. Open the `soilderivedobject` table and check the transferred records.
5. Check the related Datastreams and Observations.
6. Verify any expected records in the optional relationship tables.
7. Save the QGIS project if the target layers have been added to it.

It is also advisable to open a few copied geometries and confirm that their `guid_soilderivedobject` values refer to valid Soil Derived Objects in the target.

## Warnings

### Do Not Use the Same File as Source and Target

The source and target GeoPackages must be different files.

The tool rejects an operation in which the same GeoPackage is selected for both parameters.

### Use the Exact Geometry Table Name

The value entered in **Geometry table name** must match the table stored in the source GeoPackage.

If the table does not exist, the tool stops without copying records.

### Select the Correct Geometry Type

The selected type must match the source layer.

For example, selecting **Polygon** for a **MultiPolygon** source layer causes the tool to stop before modifying the target.

### Existing Geometry Layers Are Overwritten

If the target GeoPackage already contains a geometry layer with the selected name, that layer is replaced.

Create a backup if the existing layer contains information that must be retained.

### The Target Must Already Contain the SoilWise Schema

The tool does not create missing non-spatial SoilWise tables.

If a destination table is absent, its records cannot be copied. Use a target GeoPackage created from the correct SoilWise database structure.

### Existing Records Are Not Updated

The tool uses the existing identifiers to prevent duplicate insertion.

If a record is already present in the target, it is ignored rather than updated with values from the source. The tool is therefore intended for selective transfer, not for synchronising modifications between two existing copies.

### Optional Relationships Depend on Existing Target Records

Relationships to observed Soil Profiles, Soil Bodies or other Soil Derived Objects are copied only when both sides of the relationship can be resolved in the target.

A relationship may therefore be omitted even though it exists in the source.

### Do Not Interrupt the Process

Avoid closing QGIS, disconnecting the storage device or modifying either GeoPackage while the tool is running.

Wait until Processing reports that the operation has completed.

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
