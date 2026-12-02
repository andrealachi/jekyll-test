# GpkgToGpkg QGIS Model Documentation

> Selective synchronization of data between GeoPackages

## Introduction

The **GpkgToGpkg** model (displayed in QGIS as **Append Missing GeoPackage Records - SO23**, group *SoilWise GeoPackage Tools*, version 2.8.5) is a QGIS Model Designer workflow that compares a source GeoPackage (**SOURCE**) with a target GeoPackage (**TARGET**), both compliant with the DDL_SO_23 schema, identifies the records that are missing from the TARGET and appends them to it. The model does not perform a full overwrite and never updates or deletes existing records: each table is processed individually, a `NOT EXISTS` query identifies the records that are not yet present in the TARGET, and only those records are passed to the GDAL append operations.

The model is made of **130 components** and has a modular structure. A set of shared blocks (code lists, samplers, sampling procedures, reference data, comparison of datastreams and observations) is always executed, whereas the blocks associated with Soil Sites, Samples, observed or derived Soil Profiles, Soil Bodies and Soil Derived Objects are enabled through six Boolean parameters and ten Conditional Branch components.

> [!NOTE]
> **Key principle**  
> Synchronization is incremental: the SOURCE is read, the TARGET is queried to determine whether the relevant keys already exist, and only missing records are passed to the GDAL append operations. The datastreams and observations of soil sites, profiles, profile elements and derived objects are appended only together with the entity they refer to, when that entity is copied in the same run (see *Datastream and observation scope*).

## Model at a glance

| Property | Value |
|----------|-------|
| Model name / group | `Append Missing GeoPackage Records - SO23` / `SoilWise GeoPackage Tools` |
| Version | 2.8.5 |
| Schema | DDL_SO_23 |
| Parameters | 9 (3 file/folder parameters, 6 Boolean parameters) |
| Components | 130 |
| Tables read from SOURCE and TARGET | 33 |
| Tables written in the TARGET | 33 (46 append components) |

| Component type | QGIS algorithm | Count | Role |
|----------------|----------------|-------|------|
| Execute SQL | `qgis:executesql` | 38 | Compare a table of the SOURCE with the same table of the TARGET and return the missing records (`Find…`). |
| Conditional branch | `native:condition` | 10 | Evaluate a Boolean expression and publish a named branch (`Enable…`). |
| Extract by expression | `native:extractbyexpression` | 1 | Select the requested profile groups (`Filter Profiles by Type`). |
| Join attributes by field value | `native:joinattributestable` | 17 | Restrict the missing records to those linked to the records selected in the same run (`Filter…`, `Match…`). |
| Retain fields | `native:retainfields` | 17 | Restore the field list of the destination table after a join (`Prepare…`). |
| Convert format (GDAL) | `gdal:convertformat` | 46 | Append records to a table of the TARGET (`Append…`). |
| Save log to file | `native:savelog` | 1 | Write the Processing log to a text file (`Save Execution Log`). |

> [!NOTE]
> Component names are reported as they appear in the Model Designer.

## General workflow

1. **Input selection.** The user specifies the SOURCE, the TARGET, an optional log folder and the data groups to be copied.
2. **Condition evaluation.** Ten Conditional Branch components evaluate expressions on the parameters and produce named branches. A component that declares a branch is executed only when the corresponding expression is `true`; a component that declares no branch is always executed (subject to its dependencies).
3. **SOURCE/TARGET comparison.** Execute SQL components load a table from the SOURCE and from the TARGET (some also load supporting tables) and return the SOURCE records that have no counterpart in the TARGET. `guid` is the key of most tables; code lists, units of measure and junction tables use other keys (see *Table-by-table reference*).
4. **Relational selection.** Extract by expression selects the requested profile groups. Join attributes by field value restricts the dependent tables to the records linked to the entities selected in the same run. Retain fields restores the field list of the destination table.
5. **Append to the TARGET.** Convert format (GDAL) opens the TARGET in update mode and appends the selected records to the destination table.
6. **Optional logging.** When `log_folder` is provided, the Processing log is written to a dated text file.

### Stage overview

The components form a dependency graph, grouped here in stages 0 to 19. Stages 11 and 12 start from the same component (step 59) and are independent of each other; stage 2 and stage 4 have no predecessor among the append steps.

| Stage | Content | Steps | Branches declared by the stage |
|-------|---------|-------|--------------------------------|
| 0 | Condition evaluation (conditional branches) | 1–10 | — |
| 1 | Codelist | 11–12 | — |
| 2 | Samplers and Sampling Procedures | 13–16 | — |
| 3 | Soil Sites | 17–18 | `Soil Sites enabled` |
| 4 | Soil Plots of observed profiles | 19–20 | `Observed Profiles enabled` |
| 5 | Soil Profiles | 21–23 | `Profiles enabled` |
| 6 | Relationship between derived and observed profiles | 24–25 | `Both profile types enabled` |
| 7 | WRB qualifiers | 26–33 | `Profiles enabled` |
| 8 | Other soil names | 34–37 | `Profiles enabled` |
| 9 | Soil Bodies | 38–43 | `Soil Bodies enabled`, `Derived Profiles enabled` |
| 10 | Profile Elements and horizon notations | 44–59 | `Profiles enabled`, `Soil Sites enabled` |
| 11 | Shared reference data and preliminary datastream/observation checks | 60–75 | — |
| 12 | Soil Derived Objects, geometries and relationships | 76–85 | `Derived Objects enabled`, `Observed Profiles enabled`, `Soil Bodies enabled` |
| 13 | Datastreams and observations of Soil Sites | 86–91 | `Soil Sites enabled` |
| 14 | Datastreams and observations of Soil Profiles | 92–97 | `Profiles enabled` |
| 15 | Datastreams and observations of Profile Elements | 98–103 | `Profiles enabled` |
| 16 | Datastreams and observations of Soil Derived Objects | 104–109 | `Derived Objects enabled` |
| 17 | Sample branch (Include Sample) | 110–120 | `Sample enabled` |
| 18 | Observed profile samples | 121–129 | `Observed profile samples enabled` |
| 19 | Log export | 130 | `Log folder provided` |

## Input parameters

| Parameter | Label in the dialog | Type | Required | Default | Description |
|-----------|---------------------|------|----------|---------|-------------|
| `source_gpkg` | Source GeoPackage | File | Yes | — | Source GeoPackage from which records are read, checked and copied when required. |
| `target_gpkg` | Target GeoPackage | File | Yes | — | Target GeoPackage to which missing records are appended. It must already exist, contain the tables expected by the model and use a schema consistent with the SOURCE. |
| `log_folder` | Log Folder (optional) | Folder | No | — | Folder in which the QGIS Processing log file is saved. |
| `copy_soil_site` | Include Soil Sites | Boolean (advanced) | Yes | `True` | Copies `soilsite` records and the related datastream and observation records. |
| `copy_sample` | Include Sample | Boolean (advanced) | Yes | `True` | Copies the samples that are not linked to profile elements, their sampling records, the soil plots referenced by them, and the datastreams and observations linked to those samples. |
| `include_observed_soil_profiles_and__related_samples` | Include Observed Soil Profiles and related Samples | Boolean (advanced) | Yes | `True` | Copies observed profiles (`isderived = 0`), their soil plots, profile elements, classification tables, datastreams and observations, and the samples linked to profile elements of observed profiles with their sampling records, datastreams and observations. |
| `copy_derived_soil_profile` | Include Derived Soil Profiles | Boolean (advanced) | Yes | `True` | Copies derived profiles (`isderived = 1`), with their profile elements, classification tables, datastreams and observations. `isderivedfrom` is copied only when observed profiles are enabled as well. |
| `copy_soil_body` | Include Soil Bodies | Boolean (advanced) | Yes | `True` | Copies `soilbody` and `soilbody_geom`; also `derivedprofilepresenceinsoilbody` when derived profiles are enabled, and `isbasedonsoilbody` when Soil Derived Objects are enabled. |
| `copy_soil_derived_object` | Include Soil Derived Objects | Boolean (advanced) | Yes | `True` | Copies `soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`, the related datastreams and observations, and conditionally `isbasedonobservedsoilprofile` and `isbasedonsoilbody`. |

The parameters are available in the expressions of the model as variables with the same name (for example `@copy_soil_site`, `@log_folder`). The six Boolean parameters are flagged as *advanced* in the model definition; the model has no model variables and no outputs.

## Execution model

- **Sequential execution.** The components are executed one at a time, in an order that satisfies their dependencies. A component declares its dependencies explicitly (Depends on) or implicitly, by using the output of another component as input. Step numbers in this document are one of the possible orders that satisfy the dependencies: components that do not depend on each other may be executed in a different order.
- **Temporary results.** The outputs of Execute SQL, Extract by expression, Join and Retain components are temporary layers. Only the Convert format components write to the TARGET.
- **Branches.** A component with a declared branch is executed only if the branch expression is `true`. A component with two declared branches requires both. A component with no declared branch is always executed.

## Conditional branches

| Component | Branch | Expression | Declared by | Purpose |
|-----------|--------|------------|-------------|---------|
| step 1 Enable Soil Profile Branch | `Profiles enabled` | `@copy_derived_soil_profile = true OR @include_observed_soil_profiles_and__related_samples = true` | 36 components | Enables the common Soil Profile workflow when at least one profile group is requested. |
| step 2 Enable Soil Site Branch | `Soil Sites enabled` | `@copy_soil_site = true` | 9 components | Enables Soil Sites and the datastreams and observations of soil sites. |
| step 3 Enable Soil Body Branch | `Soil Bodies enabled` | `@copy_soil_body =true` | 7 components | Enables Soil Bodies, their geometries and the relationships that depend on them. |
| step 4 Enable Derived Object Branch | `Derived Objects enabled` | `@copy_soil_derived_object = true` | 16 components | Enables Soil Derived Objects, their geometries, their relationships and their datastreams and observations. |
| step 5 Enable Profile Derivation Links | `Both profile types enabled` | `@copy_derived_soil_profile = true AND @include_observed_soil_profiles_and__related_samples = true` | 2 components | Enables `isderivedfrom` only when both sides of the relationship are included. |
| step 6 Enable Observed Profiles | `Observed Profiles enabled` | `@include_observed_soil_profiles_and__related_samples = true` | 4 components | Enables the sections specific to observed profiles (soil plots of observed profiles, `isbasedonobservedsoilprofile`). |
| step 7 Enable Derived Profiles | `Derived Profiles enabled` | `@copy_derived_soil_profile = true` | 2 components | Enables the sections specific to derived profiles (`derivedprofilepresenceinsoilbody`). |
| step 9 Enable Sample Branch | `Sample enabled` | `@copy_sample = true` | 11 components | Enables the sample branch: samples not linked to profile elements, their sampling records, soil plots, datastreams and observations. |
| step 10 Enable Observed Profile Sample Branch | `Observed profile samples enabled` | `@include_observed_soil_profiles_and__related_samples = true` | 9 components | Enables the branch of the samples linked to profile elements of observed profiles: samples, sampling records, datastreams and observations. |
| step 8 Enable Log Export | `Log folder provided` | `@log_folder IS NOT NULL AND trim(@log_folder) <> ''` | 1 component | Enables log export only when a non-null, non-empty folder has been provided. |

> [!NOTE]
> **Important semantic detail**  
> A condition controls only the components that explicitly declare the relevant branch as a dependency. It does not behave like an `if` block surrounding an entire area of the graphical model: components without a declared branch are always executed, even when they belong to a thematic block.

## Component types and configuration

### Find missing… (Execute SQL)

Each of the 38 components reads one main table, always as the first two data sources (the SOURCE table as `input1` and the TARGET table as `input2`); 14 of them read further supporting tables (`input3`, `input4`, `input5`):

```text
input1 = <SOURCE_GPKG>|layername=<table>
input2 = <TARGET_GPKG>|layername=<table>
input3... = supporting tables of the SOURCE or of the TARGET (only for the selective queries)
```

**Plain comparison queries.** 24 components return the SOURCE records (`s`) for which no TARGET record (`t`) has the same key:

```sql
SELECT s.<field_1>, s.<field_2>, ...
FROM input1 AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM input2 AS t
    WHERE t.<key> = s.<key>            -- plus "AND t.<key_2> = s.<key_2>" for composite keys
);
```

**Selective queries.** The other 14 components add conditions on the supporting tables: for example, soil bodies and soil derived objects are selected only if they have a non-null geometry in the SOURCE, relationship tables only if the profiles or objects they refer to are present in the TARGET, and the sample queries select records according to the sampling records that link samples to profile elements. The condition applied by each query is reported in the step tables.

- The field list is explicit, and it is the field list that is later appended to the TARGET (the internal feature ID is not selected).
- Components that return a geometry read it as a field called `geometry`; the geometry output is configured as *Polygon* (17, 40, 78: soil sites, soil body geometries, soil derived object geometries) or *Point* (19, 112: soil plots), with the geometry CRS set to the project CRS, except step 78 (soil derived object geometries), which uses `EPSG:3035`. All the other components are configured without geometry.
- The result is a temporary layer.

### Filter Profiles by Type (Extract by expression)

Step 22 filters the output of step 21 with the following expression:

```text
(
    @copy_derived_soil_profile = true
    AND
    @include_observed_soil_profiles_and__related_samples = true
)
OR
(
    @copy_derived_soil_profile = true
    AND
    "isderived" = 1
)
OR
(
    @include_observed_soil_profiles_and__related_samples = true
    AND
    "isderived" = 0
)
```

- both profile groups requested: all the missing profiles pass the filter;
- only derived profiles requested: only the profiles with `isderived = 1` pass;
- only observed profiles requested: only the profiles with `isderived = 0` pass.

### Match… and Filter… (Join attributes by field value)

The 17 join components have the same configuration:

| Setting | Value |
|---------|-------|
| Join type | One-to-one: attributes of the first matching feature only |
| Discard records that could not be joined | Yes |
| Fields to copy | A single empty entry |
| Prefix of joined fields | `canc_` in 13 components, `Cancel_` in 2 components (steps 35 and 57), none in 2 components (steps 27 and 30) |

The *input layer* is always a layer of records missing in the TARGET; the *join layer* is the set of entities selected in the same run. Because non-matching records are discarded, the output contains only the records of the input layer that are linked to the join layer. The output schema is then restored by the Retain fields component that follows.

### Prepare… (Retain fields)

The 17 Retain fields components keep only the fields of the destination table, removing any field introduced by the join. The retained field lists coincide with the field lists of the corresponding Find components, with the exception of the component at step 36 (see *Points to consider*) and of the four datastream components of stages 13-16, which do not retain `guid_sample`.

### Append… (Convert format, GDAL)

All the 46 components write to the TARGET with the same pattern: the TARGET is the output of the algorithm, only the selected layer is converted (`CONVERT_ALL_LAYERS` = false) and the options listed below are passed to GDAL.

| Option | Meaning | Used by |
|--------|---------|---------|
| `-update` | Opens the existing TARGET GeoPackage in update mode | 46 components |
| `-append` | Adds the records to the existing destination table | 46 components |
| `-nln <table>` | Name of the destination table | 46 components |
| `-nlt NONE` | The destination table has no geometry | 41 components |
| `-unsetFid` | Does not transfer the internal feature ID | 45 components (all except step 12, `Append: Codelist Entries`) |
| `-nlt MULTIPOLYGON -a_srs EPSG:3035` | Geometry type and CRS assigned to the written geometries | 1 component (step 79, `Append: Derived Object Geometries`) |

The other four spatial components (without `-nlt NONE`) are `Append: Soil Sites`, `Append: Soil Plots`, `Append: Soil Plots Directly Referenced by Samples` and `Append: Soil Body Geometries`. The option `-skipfailures` is not used.

### Save Execution Log (Save log to file)

Step 130 writes the Processing log to the following file (plain text, not HTML):

```text
<LOG_FOLDER>/copy_log_<yyyyMMdd_HHmmss>.txt
```

## Step-by-step workflow

Each row describes one component of the model. **Step** is the step number used in this document, **Branch** lists the declared branches, and **Depends on** lists the steps whose completion or output is required. Display names are those of the Model Designer.

#### Field sets used in the tables

- **`DATASTREAM-FIELDS`** (22 fields): `guid`, `name`, `definition`, `description`, `type`, `codespace`, `code_unitofmeasure`, `value_min`, `value_max`, `phenomenontime_start`, `phenomenontime_end`, `resulttime_start`, `resulttime_end`, `properties`, `guid_thing`, `guid_sensor`, `guid_observedproperty`, `guid_observingprocedure`, `guid_soilsite`, `guid_soilprofile`, `guid_profileelement`, `guid_soilderivedobject`.
- **`OBSERVATION-FIELDS`** (11 fields): `guid`, `phenomenontime_start`, `phenomenontime_end`, `result_text`, `result_real`, `result_boolean`, `resulttime`, `validtime_start`, `validtime_end`, `properties`, `guid_datastream`.

The checks of `datastream` and of the sample-related datastreams read these 22 fields plus `guid_sample` (23 fields). The datastream paths of stages 13-16 retain only the 22 fields listed above.

### Stage 0: Condition evaluation (conditional branches)

The ten Conditional Branch components have no dependencies. They evaluate Boolean expressions on the model parameters and publish the named branches that the other components declare as dependencies (see *Conditional branches*). `Observed Profiles enabled` and `Observed profile samples enabled` use the same expression.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 1 | Enable Soil Profile Branch | Conditional branch | — | — | Branch `Profiles enabled`: `@copy_derived_soil_profile = true OR @include_observed_soil_profiles_and__related_samples = true` |
| 2 | Enable Soil Site Branch | Conditional branch | — | — | Branch `Soil Sites enabled`: `@copy_soil_site = true` |
| 3 | Enable Soil Body Branch | Conditional branch | — | — | Branch `Soil Bodies enabled`: `@copy_soil_body =true` |
| 4 | Enable Derived Object Branch | Conditional branch | — | — | Branch `Derived Objects enabled`: `@copy_soil_derived_object = true` |
| 5 | Enable Profile Derivation Links | Conditional branch | — | — | Branch `Both profile types enabled`: `@copy_derived_soil_profile = true AND @include_observed_soil_profiles_and__related_samples = true` |
| 6 | Enable Observed Profiles | Conditional branch | — | — | Branch `Observed Profiles enabled`: `@include_observed_soil_profiles_and__related_samples = true` |
| 7 | Enable Derived Profiles | Conditional branch | — | — | Branch `Derived Profiles enabled`: `@copy_derived_soil_profile = true` |
| 8 | Enable Log Export | Conditional branch | — | — | Branch `Log folder provided`: `@log_folder IS NOT NULL AND trim(@log_folder) <> ''` |
| 9 | Enable Sample Branch | Conditional branch | — | — | Branch `Sample enabled`: `@copy_sample = true` |
| 10 | Enable Observed Profile Sample Branch | Conditional branch | — | — | Branch `Observed profile samples enabled`: `@include_observed_soil_profiles_and__related_samples = true` |

### Stage 1: Codelist

The code lists are always compared and appended first, so that the TARGET already holds the code values referenced by the records appended in the following stages.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 11 | Find Missing Codelist Entries | Execute SQL | — | — | Reads `input1` = SOURCE `codelist`; `input2` = TARGET `codelist`. SOURCE records with no match on `id` + `collection` in the TARGET. Fields: `id`, `label`, `collection`. |
| 12 | Append: Codelist Entries | Convert format (GDAL) | — | 11 | Input: step 11 (Find Missing Codelist Entries). Appends the records to the TARGET table `codelist` (non-spatial table). Options: `-update -append -nln codelist -nlt NONE`. |

### Stage 2: Samplers and Sampling Procedures

Samplers and sampling procedures declare no branch and have no dependency: all the records missing in the TARGET are always appended. They are lookup tables referenced by `sampling`; the sampling records of stages 17 and 18 wait for them.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 13 | Find Missing Samplers | Execute SQL | — | — | Reads `input1` = SOURCE `sampler`; `input2` = TARGET `sampler`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `properties`. |
| 14 | Append: Samplers | Convert format (GDAL) | — | 13 | Input: step 13 (Find Missing Samplers). Appends the records to the TARGET table `sampler` (non-spatial table). Options: `-update -append -nln sampler -nlt NONE -unsetFid`. |
| 15 | Find Missing Sampling Procedures | Execute SQL | — | — | Reads `input1` = SOURCE `sampling_procedure`; `input2` = TARGET `sampling_procedure`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `properties`. |
| 16 | Append: Sampling Procedures | Convert format (GDAL) | — | 15 | Input: step 15 (Find Missing Sampling Procedures). Appends the records to the TARGET table `sampling_procedure` (non-spatial table). Options: `-update -append -nln sampling_procedure -nlt NONE -unsetFid`. |

### Stage 3: Soil Sites

Both components declare `Soil Sites enabled`; the check waits for the code lists (step 12). The output of step 17 (soil sites missing in the TARGET) is also used later, as join layer, to select the datastreams whose Feature of Interest (FOI) is a soil site (step 86). No other component waits for the append step.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 17 | Find Missing Soil Sites | Execute SQL | `Soil Sites enabled` | 12 | Reads `input1` = SOURCE `soilsite`; `input2` = TARGET `soilsite`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `geometry`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `soilinvestigationpurpose`, `validfrom`, `validto`, `beginlifespanversion`, `endlifespanversion`. Output geometry: Polygon (`geometry`), CRS = project CRS. |
| 18 | Append: Soil Sites | Convert format (GDAL) | `Soil Sites enabled` | 17 | Input: step 17 (Find Missing Soil Sites). Appends the records to the TARGET table `soilsite` (spatial table). Options: `-update -append -nln soilsite -unsetFid`. |

### Stage 4: Soil Plots of observed profiles

Only the soil plots that are the `location` of an observed profile of the SOURCE and are missing in the TARGET are selected. The stage does not depend on the Soil Site block: the soil sites referenced by the plots (`locatedon`) are not appended by this stage.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 19 | Find Missing Soil Plots for Observed Profiles | Execute SQL | `Observed Profiles enabled` | — | Reads `input1` = SOURCE `soilplot`; `input2` = TARGET `soilplot`; `input3` = SOURCE `soilprofile`. Soil plots that are the `location` of an observed profile (`isderived = 0`) of the SOURCE and are missing in the TARGET. Fields: `guid`, `geometry`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `soilplottype`, `beginlifespanversion`, `endlifespanversion`, `locatedon`. Output geometry: Point (`geometry`), CRS = project CRS. |
| 20 | Append: Soil Plots | Convert format (GDAL) | `Observed Profiles enabled` | 19 | Input: step 19 (Find Missing Soil Plots for Observed Profiles). Appends the records to the TARGET table `soilplot` (spatial table). Options: `-update -append -nln soilplot -unsetFid`. |

### Stage 5: Soil Profiles

All the profiles missing in the TARGET are read; step 22 keeps only the requested profile groups (see *Filter Profiles by Type*). The output of the filter is the reference set used by the following stages (WRB qualifiers, other soil names, profile elements, datastreams).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 21 | Find Missing Soil Profiles | Execute SQL | `Profiles enabled` | 20 | Reads `input1` = SOURCE `soilprofile`; `input2` = TARGET `soilprofile`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `localidentifier`, `beginlifespanversion`, `endlifespanversion`, `validfrom`, `validto`, `isderived`, `wrbversion`, `wrbreferencesoilgroup`, `isoriginalclassification`, `location`. |
| 22 | Filter Profiles by Type | Extract by expression | `Profiles enabled` | 21 | Input: step 21 (Find Missing Soil Profiles). Keeps the features that satisfy the profile-selection expression (see *Filter Profiles by Type*). |
| 23 | Append: Soil Profiles | Convert format (GDAL) | `Profiles enabled` | 22 | Input: step 22 (Filter Profiles by Type). Appends the records to the TARGET table `soilprofile` (non-spatial table). Options: `-update -append -nln soilprofile -nlt NONE -unsetFid`. |

### Stage 6: Relationship between derived and observed profiles

The relationship records are appended only when both observed and derived profiles are requested (`Both profile types enabled`), and only for links whose two profiles are already present in the TARGET (which includes the profiles appended in stage 5).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 24 | Find Missing Profile Derivation Links | Execute SQL | `Both profile types enabled` | 23 | Reads `input1` = SOURCE `isderivedfrom`; `input2` = TARGET `isderivedfrom`; `input3` = TARGET `soilprofile`. SOURCE links missing in the TARGET whose `guid_base` is a derived profile (`isderived = 1`) and whose `guid_related` is an observed profile (`isderived = 0`), both already present in the TARGET `soilprofile`. Fields: `guid_base`, `guid_related`. |
| 25 | Append: Profile Derivation Links | Convert format (GDAL) | `Both profile types enabled` | 23, 24 | Input: step 24 (Find Missing Profile Derivation Links). Appends the records to the TARGET table `isderivedfrom` (non-spatial table). Options: `-update -append -nln isderivedfrom -nlt NONE -unsetFid`. |

### Stage 7: WRB qualifiers

The qualifier group links are restricted to the profiles selected in step 22; the qualifier group types are restricted to the types referenced by those links. The types (step 32) are appended before the links (step 33).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 26 | Find Missing Profile-WRB Links | Execute SQL | `Profiles enabled` | 25 | Reads `input1` = SOURCE `wrbqualifiergroup_profile`; `input2` = TARGET `wrbqualifiergroup_profile`. SOURCE records with no match on `guid_soilprofile` + `guid_wrbqualifiergrouptype` in the TARGET. Fields: `guid_soilprofile`, `guid_wrbqualifiergrouptype`, `qualifierposition`. |
| 27 | Match Profiles to WRB Links | Join attributes by field value | — | 22, 26 | Input layer: step 26 (Find Missing Profile-WRB Links). Join layer: step 22 (Filter Profiles by Type). Match: `guid_soilprofile` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; no prefix. The output schema is restored by the next Retain fields component. |
| 28 | Prepare Profile-WRB Links | Retain fields | — | 27 | Input: step 27 (Match Profiles to WRB Links). Keeps only: `guid_soilprofile`, `guid_wrbqualifiergrouptype`, `qualifierposition`. |
| 29 | Find Missing WRB Qualifier Groups | Execute SQL | `Profiles enabled` | 28 | Reads `input1` = SOURCE `wrbqualifiergrouptype`; `input2` = TARGET `wrbqualifiergrouptype`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `wrbversion`, `qualifierplace`, `wrbqualifier`, `wrbspecifier_1`, `wrbspecifier_2`. |
| 30 | Match WRB Links to Qualifier Groups | Join attributes by field value | — | 28, 29 | Input layer: step 29 (Find Missing WRB Qualifier Groups). Join layer: step 28 (Prepare Profile-WRB Links). Match: `guid` (input) = `guid_wrbqualifiergrouptype` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; no prefix. The output schema is restored by the next Retain fields component. |
| 31 | Prepare WRB Qualifier Groups | Retain fields | — | 30 | Input: step 30 (Match WRB Links to Qualifier Groups). Keeps only: `guid`, `wrbversion`, `qualifierplace`, `wrbqualifier`, `wrbspecifier_1`, `wrbspecifier_2`. |
| 32 | Append: WRB Qualifier Groups | Convert format (GDAL) | `Profiles enabled` | 31 | Input: step 31 (Prepare WRB Qualifier Groups). Appends the records to the TARGET table `wrbqualifiergrouptype` (non-spatial table). Options: `-update -append -nln wrbqualifiergrouptype -nlt NONE -unsetFid`. |
| 33 | Append: Profile-WRB Links | Convert format (GDAL) | `Profiles enabled` | 28, 32 | Input: step 28 (Prepare Profile-WRB Links). Appends the records to the TARGET table `wrbqualifiergroup_profile` (non-spatial table). Options: `-update -append -nln wrbqualifiergroup_profile -nlt NONE -unsetFid`. |

### Stage 8: Other soil names

All the records missing in the TARGET are appended by step 37. The join and retain components of this stage run, but their output is not the input of the copy component (see *Points to consider*).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 34 | Find Missing Other Soil Names | Execute SQL | `Profiles enabled` | 33 | Reads `input1` = SOURCE `othersoilnametype`; `input2` = TARGET `othersoilnametype`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `othersoilname_type`, `othersoilname_class`, `isoriginalclassification`, `othersoilname`. |
| 35 | Match Profiles to Other Soil Names | Join attributes by field value | — | 22, 29, 34 | Input layer: step 34 (Find Missing Other Soil Names). Join layer: step 22 (Filter Profiles by Type). Match: `othersoilname` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `Cancel_`. The output schema is restored by the next Retain fields component. |
| 36 | Prepare Other Soil Names | Retain fields | — | 35 | Input: step 35 (Match Profiles to Other Soil Names). Keeps only: `guid`, `othersoilname_type`, `othersoilname`, `isoriginalclassification`, `othersoilname`. |
| 37 | Append: Other Soil Names | Convert format (GDAL) | `Profiles enabled` | 34, 36 | Input: step 34 (Find Missing Other Soil Names). Appends the records to the TARGET table `othersoilnametype` (non-spatial table). Options: `-update -append -nln othersoilnametype -nlt NONE -unsetFid`. |

### Stage 9: Soil Bodies

Only the soil bodies that have at least one non-null geometry in the SOURCE `soilbody_geom` are selected; all the missing geometry records are appended. The presence of derived profiles in soil bodies (step 43) requires `Soil Bodies enabled` and `Derived Profiles enabled` together.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 38 | Find Missing Soil Bodies | Execute SQL | `Soil Bodies enabled` | 37 | Reads `input1` = SOURCE `soilbody`; `input2` = TARGET `soilbody`; `input3` = SOURCE `soilbody_geom`. Soil bodies that have at least one non-null geometry in the SOURCE `soilbody_geom` and are missing in the TARGET. Fields: `guid`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `beginlifespanversion`, `endlifespanversion`, `soilbodylabel`. |
| 39 | Append: Soil Bodies | Convert format (GDAL) | `Soil Bodies enabled` | 38 | Input: step 38 (Find Missing Soil Bodies). Appends the records to the TARGET table `soilbody` (non-spatial table). Options: `-update -append -nln soilbody -nlt NONE -unsetFid`. |
| 40 | Find Missing Soil Body Geometries | Execute SQL | `Soil Bodies enabled` | 39 | Reads `input1` = SOURCE `soilbody_geom`; `input2` = TARGET `soilbody_geom`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `geometry`, `guid_soilbody`. Output geometry: Polygon (`geometry`), CRS = project CRS. |
| 41 | Append: Soil Body Geometries | Convert format (GDAL) | `Soil Bodies enabled` | 40 | Input: step 40 (Find Missing Soil Body Geometries). Appends the records to the TARGET table `soilbody_geom` (spatial table). Options: `-update -append -nln soilbody_geom -unsetFid`. |
| 42 | Find Missing Derived Profile Presence | Execute SQL | `Derived Profiles enabled` | 41 | Reads `input1` = SOURCE `derivedprofilepresenceinsoilbody`; `input2` = TARGET `derivedprofilepresenceinsoilbody`; `input3` = SOURCE `soilbody_geom`. SOURCE records missing in the TARGET that refer to a soil body having at least one non-null geometry in the SOURCE `soilbody_geom`. Fields: `guid_soilbody`, `guid_soilprofile`, `lowervalue`, `uppervalue`. |
| 43 | Append: Derived Profile Presence | Convert format (GDAL) | `Soil Bodies enabled`, `Derived Profiles enabled` | 42 | Input: step 42 (Find Missing Derived Profile Presence). Appends the records to the TARGET table `derivedprofilepresenceinsoilbody` (non-spatial table). Options: `-update -append -nln derivedprofilepresenceinsoilbody -nlt NONE -unsetFid`. |

### Stage 10: Profile Elements and horizon notations

Profile elements are restricted to the selected profiles; each following block (links to other horizon notations, other horizon notation types, FAO horizon notations) is restricted through a join to the records selected by the previous block. Every block is made of a check, a join, a retain and a copy component.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 44 | Find Missing Profile Elements | Execute SQL | `Profiles enabled` | 43 | Reads `input1` = SOURCE `profileelement`; `input2` = TARGET `profileelement`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `profileelementdepthrange_uppervalue`, `profileelementdepthrange_lowervalue`, `beginlifespanversion`, `endlifespanversion`, `layertype`, `layerrocktype`, `layergenesisprocess`, `layergenesisenviroment`, `layergenesisprocessstate`, `profileelementtype`, `ispartof`. |
| 45 | Filter Elements: Selected Profiles | Join attributes by field value | `Profiles enabled` | 22, 44 | Input layer: step 44 (Find Missing Profile Elements). Join layer: step 22 (Filter Profiles by Type). Match: `ispartof` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 46 | Prepare Profile Elements | Retain fields | `Profiles enabled` | 45 | Input: step 45 (Filter Elements: Selected Profiles). Keeps only: `guid`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `profileelementdepthrange_uppervalue`, `profileelementdepthrange_lowervalue`, `beginlifespanversion`, `endlifespanversion`, `layertype`, `layerrocktype`, `layergenesisprocess`, `layergenesisenviroment`, `layergenesisprocessstate`, `profileelementtype`, `ispartof`. |
| 47 | Append: Profile Elements | Convert format (GDAL) | `Profiles enabled` | 46 | Input: step 46 (Prepare Profile Elements). Appends the records to the TARGET table `profileelement` (non-spatial table). Options: `-update -append -nln profileelement -nlt NONE -unsetFid`. |
| 48 | Find Missing Horizon-Element Links | Execute SQL | `Profiles enabled` | 47 | Reads `input1` = SOURCE `otherhorizon_profileelement`; `input2` = TARGET `otherhorizon_profileelement`. SOURCE records with no match on `guid_profileelement` + `guid_otherhorizonnotationtype` in the TARGET. Fields: `guid_profileelement`, `guid_otherhorizonnotationtype`. |
| 49 | Filter Horizon-Element Links | Join attributes by field value | `Profiles enabled` | 46, 48 | Input layer: step 48 (Find Missing Horizon-Element Links). Join layer: step 46 (Prepare Profile Elements). Match: `guid_profileelement` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 50 | Prepare Horizon-Element Links | Retain fields | `Profiles enabled` | 49 | Input: step 49 (Filter Horizon-Element Links). Keeps only: `guid_profileelement`, `guid_otherhorizonnotationtype`. |
| 51 | Append: Horizon-Element Links | Convert format (GDAL) | `Profiles enabled` | 50 | Input: step 50 (Prepare Horizon-Element Links). Appends the records to the TARGET table `otherhorizon_profileelement` (non-spatial table). Options: `-update -append -nln otherhorizon_profileelement -nlt NONE -unsetFid`. |
| 52 | Find Missing Other Horizon Notations | Execute SQL | `Soil Sites enabled` | 51 | Reads `input1` = SOURCE `otherhorizonnotationtype`; `input2` = TARGET `otherhorizonnotationtype`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `horizonnotation`, `isoriginalclassification`. |
| 53 | Filter Other Horizon Notations | Join attributes by field value | `Profiles enabled` | 50, 52 | Input layer: step 52 (Find Missing Other Horizon Notations). Join layer: step 50 (Prepare Horizon-Element Links). Match: `guid` (input) = `guid_otherhorizonnotationtype` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 54 | Prepare Other Horizon Notations | Retain fields | `Profiles enabled` | 53 | Input: step 53 (Filter Other Horizon Notations). Keeps only: `guid`, `horizonnotation`, `isoriginalclassification`. |
| 55 | Append: Other Horizon Notations | Convert format (GDAL) | `Profiles enabled` | 54 | Input: step 54 (Prepare Other Horizon Notations). Appends the records to the TARGET table `otherhorizonnotationtype` (non-spatial table). Options: `-update -append -nln otherhorizonnotationtype -nlt NONE -unsetFid`. |
| 56 | Find Missing FAO Horizon Notations | Execute SQL | `Profiles enabled` | 55 | Reads `input1` = SOURCE `faohorizonnotationtype`; `input2` = TARGET `faohorizonnotationtype`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `faohorizondiscontinuity`, `faohorizonmaster_1`, `faohorizonmaster_2`, `faohorizonsubordinate_1`, `faohorizonsubordinate_2`, `faohorizonsubordinate_3`, `faohorizonvertical`, `faoprime`, `isoriginalclassification`, `guid_profileelement`. |
| 57 | Filter FAO Horizon Notations | Join attributes by field value | `Profiles enabled` | 46, 56 | Input layer: step 56 (Find Missing FAO Horizon Notations). Join layer: step 46 (Prepare Profile Elements). Match: `guid_profileelement` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `Cancel_`. The output schema is restored by the next Retain fields component. |
| 58 | Prepare FAO Horizon Notations | Retain fields | `Profiles enabled` | 57 | Input: step 57 (Filter FAO Horizon Notations). Keeps only: `guid`, `faohorizondiscontinuity`, `faohorizonmaster_1`, `faohorizonmaster_2`, `faohorizonsubordinate_1`, `faohorizonsubordinate_2`, `faohorizonsubordinate_3`, `faohorizonvertical`, `faoprime`, `isoriginalclassification`, `guid_profileelement`. |
| 59 | Append: FAO Horizon Notations | Convert format (GDAL) | `Profiles enabled` | 58 | Input: step 58 (Prepare FAO Horizon Notations). Appends the records to the TARGET table `faohorizonnotationtype` (non-spatial table). Options: `-update -append -nln faohorizonnotationtype -nlt NONE -unsetFid`. |

### Stage 11: Shared reference data and preliminary datastream/observation checks

None of the components of this stage declares a branch: the shared reference tables are always compared and appended. The stage ends with the checks of `datastream` (step 74) and `observation` (step 75), whose outputs feed stages 13-18.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 60 | Find Missing Observed Properties | Execute SQL | — | 59 | Reads `input1` = SOURCE `observedproperty`; `input2` = TARGET `observedproperty`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `properties`, `source`. |
| 61 | Append: Observed Properties | Convert format (GDAL) | — | 60 | Input: step 60 (Find Missing Observed Properties). Appends the records to the TARGET table `observedproperty` (non-spatial table). Options: `-update -append -nln observedproperty -nlt NONE -unsetFid`. |
| 62 | Find Missing Sensors | Execute SQL | — | 61 | Reads `input1` = SOURCE `sensor`; `input2` = TARGET `sensor`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `encodingtype`, `metadata`, `properties`. |
| 63 | Append: Sensors | Convert format (GDAL) | — | 62 | Input: step 62 (Find Missing Sensors). Appends the records to the TARGET table `sensor` (non-spatial table). Options: `-update -append -nln sensor -nlt NONE -unsetFid`. |
| 64 | Find Missing Observing Procedures | Execute SQL | — | 63 | Reads `input1` = SOURCE `observingprocedure`; `input2` = TARGET `observingprocedure`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `properties`. |
| 65 | Append: Observing Procedures | Convert format (GDAL) | — | 64 | Input: step 64 (Find Missing Observing Procedures). Appends the records to the TARGET table `observingprocedure` (non-spatial table). Options: `-update -append -nln observingprocedure -nlt NONE -unsetFid`. |
| 66 | Find Missing Procedure-Property Links | Execute SQL | — | 65 | Reads `input1` = SOURCE `obsprocedure_obsdproperty`; `input2` = TARGET `obsprocedure_obsdproperty`. SOURCE records with no match on `guid_observingprocedure` + `guid_observedproperty` in the TARGET. Fields: `guid_observingprocedure`, `guid_observedproperty`. |
| 67 | Append: Procedure-Property Links | Convert format (GDAL) | — | 66 | Input: step 66 (Find Missing Procedure-Property Links). Appends the records to the TARGET table `obsprocedure_obsdproperty` (non-spatial table). Options: `-update -append -nln obsprocedure_obsdproperty -nlt NONE -unsetFid`. |
| 68 | Find Missing Procedure-Sensor Links | Execute SQL | — | 67 | Reads `input1` = SOURCE `obsprocedure_sensor`; `input2` = TARGET `obsprocedure_sensor`. SOURCE records with no match on `guid_observingprocedure` + `guid_sensor` in the TARGET. Fields: `guid_observingprocedure`, `guid_sensor`. |
| 69 | Append: Procedure-Sensor Links | Convert format (GDAL) | — | 68 | Input: step 68 (Find Missing Procedure-Sensor Links). Appends the records to the TARGET table `obsprocedure_sensor` (non-spatial table). Options: `-update -append -nln obsprocedure_sensor -nlt NONE -unsetFid`. |
| 70 | Find Missing Things | Execute SQL | — | 69 | Reads `input1` = SOURCE `thing`; `input2` = TARGET `thing`. SOURCE records with no match on `guid` in the TARGET. Fields: `guid`, `name`, `definition`, `description`, `properties`. |
| 71 | Append: Things | Convert format (GDAL) | — | 70 | Input: step 70 (Find Missing Things). Appends the records to the TARGET table `thing` (non-spatial table). Options: `-update -append -nln thing -nlt NONE -unsetFid`. |
| 72 | Find Missing Units of Measure | Execute SQL | — | 71 | Reads `input1` = SOURCE `unitofmeasure`; `input2` = TARGET `unitofmeasure`. SOURCE records with no match on `code` in the TARGET. Fields: `code`, `label`, `symbol`, `qudt_unit`, `base_qudt_unit`, `base_qudt_label`, `conversionoffset`, `conversionmultiplier`. |
| 73 | Append: Units of Measure | Convert format (GDAL) | — | 72 | Input: step 72 (Find Missing Units of Measure). Appends the records to the TARGET table `unitofmeasure` (non-spatial table). Options: `-update -append -nln unitofmeasure -nlt NONE -unsetFid`. |
| 74 | Find Missing Datastreams | Execute SQL | — | 73 | Reads `input1` = SOURCE `datastream`; `input2` = TARGET `datastream`. SOURCE records with no match on `guid` in the TARGET. Fields: `DATASTREAM-FIELDS` + `guid_sample` (23 fields). |
| 75 | Find Missing Observations | Execute SQL | — | 74 | Reads `input1` = SOURCE `observation`; `input2` = TARGET `observation`. SOURCE records with no match on `guid` in the TARGET. Fields: `OBSERVATION-FIELDS` (11 fields). |

### Stage 12: Soil Derived Objects, geometries and relationships

This stage starts from step 59, like stage 11, and is independent of it. The soil derived objects (step 77) are appended as attribute records, then their geometries (step 79) are appended to `soilderivedobject_geom` for the parent objects that exist in the TARGET. The relationship tables follow: `isbasedonobservedsoilprofile` requires `Derived Objects enabled` and `Observed Profiles enabled`, `isbasedonsoilbody` requires `Soil Bodies enabled` and `Derived Objects enabled`.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 76 | Find Missing Soil Derived Objects | Execute SQL | `Derived Objects enabled` | 59 | Reads `input1` = SOURCE `soilderivedobject`; `input2` = TARGET `soilderivedobject`; `input3` = SOURCE `soilderivedobject_geom`. Soil derived objects that have at least one non-null geometry in the SOURCE `soilderivedobject_geom` and are missing in the TARGET. Fields: `guid`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`. |
| 77 | Append: Soil Derived Objects | Convert format (GDAL) | `Derived Objects enabled` | 76 | Input: step 76 (Find Missing Soil Derived Objects). Appends the records to the TARGET table `soilderivedobject` (non-spatial table). Options: `-update -append -nln soilderivedobject -nlt NONE -unsetFid`. |
| 78 | Find Missing Derived Object Geometries | Execute SQL | `Derived Objects enabled` | 77 | Reads `input1` = SOURCE `soilderivedobject_geom`; `input2` = TARGET `soilderivedobject_geom`; `input3` = TARGET `soilderivedobject`. Non-null geometries of the SOURCE `soilderivedobject_geom` that are missing in the TARGET and whose parent object (`guid_soilderivedobject`) exists in the TARGET `soilderivedobject`. Fields: `guid`, `geometry`, `guid_soilderivedobject`. Output geometry: Polygon (`geometry`), CRS = EPSG:3035. |
| 79 | Append: Derived Object Geometries | Convert format (GDAL) | `Derived Objects enabled` | 78 | Input: step 78 (Find Missing Derived Object Geometries). Appends the records to the TARGET table `soilderivedobject_geom` (spatial table). Options: `-update -append -nln soilderivedobject_geom -unsetFid -nlt MULTIPOLYGON -a_srs EPSG:3035`. |
| 80 | Find Missing Derived Object Links | Execute SQL | `Derived Objects enabled` | 77 | Reads `input1` = SOURCE `isbasedonsoilderivedobject`; `input2` = TARGET `isbasedonsoilderivedobject`. SOURCE records with no match on `guid_base` + `guid_related` in the TARGET. Fields: `guid_base`, `guid_related`. |
| 81 | Append: Derived Object Links | Convert format (GDAL) | `Derived Objects enabled` | 80 | Input: step 80 (Find Missing Derived Object Links). Appends the records to the TARGET table `isbasedonsoilderivedobject` (non-spatial table). Options: `-update -append -nln isbasedonsoilderivedobject -nlt NONE -unsetFid`. |
| 82 | Find Missing Object-Profile Links | Execute SQL | `Derived Objects enabled`, `Observed Profiles enabled` | 23, 81 | Reads `input1` = SOURCE `isbasedonobservedsoilprofile`; `input2` = TARGET `isbasedonobservedsoilprofile`; `input3` = TARGET `soilprofile`; `input4` = TARGET `soilderivedobject`. SOURCE links missing in the TARGET whose profile is an observed profile (`isderived = 0`) present in the TARGET `soilprofile` and whose derived object is present in the TARGET `soilderivedobject`. Fields: `guid_soilderivedobject`, `guid_soilprofile`. |
| 83 | Append: Object-Profile Links | Convert format (GDAL) | `Derived Objects enabled`, `Observed Profiles enabled` | 82 | Input: step 82 (Find Missing Object-Profile Links). Appends the records to the TARGET table `isbasedonobservedsoilprofile` (non-spatial table). Options: `-update -append -nln isbasedonobservedsoilprofile -nlt NONE -unsetFid`. |
| 84 | Find Missing Object-Soil Body Links | Execute SQL | `Soil Bodies enabled`, `Derived Objects enabled` | 83 | Reads `input1` = SOURCE `isbasedonsoilbody`; `input2` = TARGET `isbasedonsoilbody`. SOURCE records with no match on `guid_soilderivedobject` + `guid_soilbody` in the TARGET. Fields: `guid_soilderivedobject`, `guid_soilbody`. |
| 85 | Append: Object-Soil Body Links | Convert format (GDAL) | `Soil Bodies enabled`, `Derived Objects enabled` | 84 | Input: step 84 (Find Missing Object-Soil Body Links). Appends the records to the TARGET table `isbasedonsoilbody` (non-spatial table). Options: `-update -append -nln isbasedonsoilbody -nlt NONE -unsetFid`. |

### Stage 13: Datastreams and observations of Soil Sites

Datastreams are selected by joining the missing datastreams (step 74) with the soil sites that were found missing in the TARGET (step 17); observations are selected by joining the missing observations (step 75) with the datastreams just selected.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 86 | Filter Datastreams: Soil Sites | Join attributes by field value | `Soil Sites enabled` | 17, 74, 75 | Input layer: step 74 (Find Missing Datastreams). Join layer: step 17 (Find Missing Soil Sites). Match: `guid_soilsite` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 87 | Prepare Soil Site Datastreams | Retain fields | `Soil Sites enabled` | 86 | Input: step 86 (Filter Datastreams: Soil Sites). Keeps only: `DATASTREAM-FIELDS` (22 fields). |
| 88 | Append: Soil Site Datastreams | Convert format (GDAL) | `Soil Sites enabled` | 87 | Input: step 87 (Prepare Soil Site Datastreams). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 89 | Filter Observations: Soil Sites | Join attributes by field value | `Soil Sites enabled` | 75, 87, 88 | Input layer: step 75 (Find Missing Observations). Join layer: step 87 (Prepare Soil Site Datastreams). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 90 | Prepare Soil Site Observations | Retain fields | `Soil Sites enabled` | 89 | Input: step 89 (Filter Observations: Soil Sites). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 91 | Append: Soil Site Observations | Convert format (GDAL) | `Soil Sites enabled` | 90 | Input: step 90 (Prepare Soil Site Observations). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 14: Datastreams and observations of Soil Profiles

Same pattern as stage 13, with the join layer being step 22 (the selected profiles).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 92 | Filter Datastreams: Soil Profiles | Join attributes by field value | `Profiles enabled` | 22, 74, 91 | Input layer: step 74 (Find Missing Datastreams). Join layer: step 22 (Filter Profiles by Type). Match: `guid_soilprofile` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 93 | Prepare Soil Profile Datastreams | Retain fields | `Profiles enabled` | 92 | Input: step 92 (Filter Datastreams: Soil Profiles). Keeps only: `DATASTREAM-FIELDS` (22 fields). |
| 94 | Append: Soil Profile Datastreams | Convert format (GDAL) | `Profiles enabled` | 93 | Input: step 93 (Prepare Soil Profile Datastreams). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 95 | Filter Observations: Soil Profiles | Join attributes by field value | `Profiles enabled` | 75, 93, 94 | Input layer: step 75 (Find Missing Observations). Join layer: step 93 (Prepare Soil Profile Datastreams). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 96 | Prepare Soil Profile Observations | Retain fields | `Profiles enabled` | 95 | Input: step 95 (Filter Observations: Soil Profiles). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 97 | Append: Soil Profile Observations | Convert format (GDAL) | `Profiles enabled` | 96 | Input: step 96 (Prepare Soil Profile Observations). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 15: Datastreams and observations of Profile Elements

Same pattern as stage 13, with the join layer being step 46 (the profile elements selected for copy).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 98 | Filter Datastreams: Profile Elements | Join attributes by field value | `Profiles enabled` | 46, 74, 97 | Input layer: step 74 (Find Missing Datastreams). Join layer: step 46 (Prepare Profile Elements). Match: `guid_profileelement` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 99 | Prepare Profile Element Datastreams | Retain fields | `Profiles enabled` | 98 | Input: step 98 (Filter Datastreams: Profile Elements). Keeps only: `DATASTREAM-FIELDS` (22 fields). |
| 100 | Append: Profile Element Datastreams | Convert format (GDAL) | `Profiles enabled` | 99 | Input: step 99 (Prepare Profile Element Datastreams). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 101 | Filter Observations: Profile Elements | Join attributes by field value | `Profiles enabled` | 75, 99, 100 | Input layer: step 75 (Find Missing Observations). Join layer: step 99 (Prepare Profile Element Datastreams). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 102 | Prepare Profile Element Observations | Retain fields | `Profiles enabled` | 101 | Input: step 101 (Filter Observations: Profile Elements). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 103 | Append: Profile Element Observations | Convert format (GDAL) | `Profiles enabled` | 102 | Input: step 102 (Prepare Profile Element Observations). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 16: Datastreams and observations of Soil Derived Objects

Same pattern as stage 13, with the join layer being step 76 (the soil derived objects found missing in the TARGET).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 104 | Filter Datastreams: Derived Objects | Join attributes by field value | `Derived Objects enabled` | 74, 76, 103 | Input layer: step 74 (Find Missing Datastreams). Join layer: step 76 (Find Missing Soil Derived Objects). Match: `guid_soilderivedobject` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 105 | Prepare Derived Object Datastreams | Retain fields | `Derived Objects enabled` | 104 | Input: step 104 (Filter Datastreams: Derived Objects). Keeps only: `DATASTREAM-FIELDS` (22 fields). |
| 106 | Append: Derived Object Datastreams | Convert format (GDAL) | `Derived Objects enabled` | 105 | Input: step 105 (Prepare Derived Object Datastreams). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 107 | Filter Observations: Derived Objects | Join attributes by field value | `Derived Objects enabled` | 75, 105, 106 | Input layer: step 75 (Find Missing Observations). Join layer: step 105 (Prepare Derived Object Datastreams). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 108 | Prepare Derived Object Observations | Retain fields | `Derived Objects enabled` | 107 | Input: step 107 (Filter Observations: Derived Objects). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 109 | Append: Derived Object Observations | Convert format (GDAL) | `Derived Objects enabled` | 108 | Input: step 108 (Prepare Derived Object Observations). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 17: Sample branch (Include Sample)

All the components declare `Sample enabled`. The stage appends the samples that are not linked to profile elements (step 111), the soil plots referenced by their sampling records (step 113), the sampling records (step 115, which waits for samples, samplers, sampling procedures and plots), the datastreams of those samples (step 117) and their observations (step 120). The soil sites referenced by the appended plots are not copied by this stage.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 110 | Find Samples Not Linked to ProfileElements | Execute SQL | `Sample enabled` | — | Reads `input1` = SOURCE `sample`; `input2` = TARGET `sample`; `input3` = SOURCE `sampling`. Samples missing in the TARGET that are not referenced, in the SOURCE `sampling`, by any record with a profile element (`guid_profileelement` NOT NULL). Fields: `guid`, `name`, `sampledepthrange_uppervalue`, `sampledepthrange_lowervalue`, `properties`. |
| 111 | Append: Samples | Convert format (GDAL) | `Sample enabled` | 110 | Input: step 110 (Find Samples Not Linked to ProfileElements). Appends the records to the TARGET table `sample` (non-spatial table). Options: `-update -append -nln sample -nlt NONE -unsetFid`. |
| 112 | Find Soil Plots Directly Referenced by Samples | Execute SQL | `Sample enabled` | — | Reads `input1` = SOURCE `sampling`; `input2` = SOURCE `soilplot`; `input3` = TARGET `soilplot`. Soil plots referenced (`locatedon`) by SOURCE sampling records that have a sample (`guid_sample` NOT NULL) and no profile element, and that are missing in the TARGET. Fields: `guid`, `geometry`, `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `soilplottype`, `beginlifespanversion`, `endlifespanversion`, `locatedon`. Output geometry: Point (`geometry`), CRS = project CRS. |
| 113 | Append: Soil Plots Directly Referenced by Samples | Convert format (GDAL) | `Sample enabled` | 112 | Input: step 112 (Find Soil Plots Directly Referenced by Samples). Appends the records to the TARGET table `soilplot` (spatial table). Options: `-update -append -nln soilplot -unsetFid`. |
| 114 | Find Sampling Records Not Linked to ProfileElements | Execute SQL | `Sample enabled` | 14, 16, 111, 113 | Reads `input1` = SOURCE `sampling`; `input2` = TARGET `sampling`; `input3` = SOURCE `sample`. SOURCE sampling records missing in the TARGET with a sample (`guid_sample` NOT NULL) that exists in the SOURCE `sample`, without profile element (`guid_profileelement` NULL), whose sample is not linked to a profile element by any other sampling record. Fields: `guid`, `samplingtime`, `locatedon`, `guid_sample`, `guid_sampler`, `guid_sampling_procedure`, `guid_profileelement`, `properties`. |
| 115 | Append: Sampling Records | Convert format (GDAL) | `Sample enabled` | 114 | Input: step 114 (Find Sampling Records Not Linked to ProfileElements). Appends the records to the TARGET table `sampling` (non-spatial table). Options: `-update -append -nln sampling -nlt NONE -unsetFid`. |
| 116 | Find Datastreams for Samples Not Linked to ProfileElements | Execute SQL | `Sample enabled` | 111, 115 | Reads `input1` = SOURCE `datastream`; `input2` = TARGET `datastream`; `input3` = SOURCE `sample`; `input4` = SOURCE `sampling`. Datastreams missing in the TARGET whose FOI is a sample (`guid_sample` NOT NULL, sample in the SOURCE `sample`) that is not linked to a profile element by any SOURCE sampling record. Fields: `DATASTREAM-FIELDS` + `guid_sample` (23 fields). |
| 117 | Append: Sample-Related Datastreams | Convert format (GDAL) | `Sample enabled` | 116 | Input: step 116 (Find Datastreams for Samples Not Linked to ProfileElements). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 118 | Filter Observations: Sample Branch | Join attributes by field value | `Sample enabled` | 75, 116, 117 | Input layer: step 75 (Find Missing Observations). Join layer: step 116 (Find Datastreams for Samples Not Linked to ProfileElements). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 119 | Prepare Sample Observations | Retain fields | `Sample enabled` | 118 | Input: step 118 (Filter Observations: Sample Branch). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 120 | Append: Sample Observations | Convert format (GDAL) | `Sample enabled` | 119 | Input: step 119 (Prepare Sample Observations). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 18: Observed profile samples

All the components declare `Observed profile samples enabled`. The stage appends the samples linked to profile elements of observed profiles (step 122), their sampling records (step 124, which waits for the profiles, the profile elements, the samples, the samplers and the sampling procedures), the datastreams linked to those samples or profile elements (step 126, which waits for the profile and profile element datastreams) and their observations (step 129).

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 121 | Find Samples for Observed Profiles | Execute SQL | `Observed profile samples enabled` | — | Reads `input1` = SOURCE `sample`; `input2` = SOURCE `sampling`; `input3` = SOURCE `profileelement`; `input4` = SOURCE `soilprofile`; `input5` = TARGET `sample`. Samples of the SOURCE linked, through a sampling record, to a profile element of an observed profile (`isderived = 0`) and missing in the TARGET `sample`. Fields: `guid`, `name`, `sampledepthrange_uppervalue`, `sampledepthrange_lowervalue`, `properties`. |
| 122 | Append: Samples for Observed Profiles | Convert format (GDAL) | `Observed profile samples enabled` | 121 | Input: step 121 (Find Samples for Observed Profiles). Appends the records to the TARGET table `sample` (non-spatial table). Options: `-update -append -nln sample -nlt NONE -unsetFid`. |
| 123 | Find Sampling Records for Observed Profiles | Execute SQL | `Observed profile samples enabled` | 14, 16, 23, 47, 122 | Reads `input1` = SOURCE `sampling`; `input2` = SOURCE `profileelement`; `input3` = SOURCE `soilprofile`; `input4` = TARGET `sampling`. SOURCE sampling records (with `guid_sample` NOT NULL) linked to a profile element of an observed profile (`isderived = 0`) and missing in the TARGET `sampling`. Fields: `guid`, `samplingtime`, `locatedon`, `guid_sample`, `guid_sampler`, `guid_sampling_procedure`, `guid_profileelement`, `properties`. |
| 124 | Append: Sampling Records for Observed Profiles | Convert format (GDAL) | `Observed profile samples enabled` | 123 | Input: step 123 (Find Sampling Records for Observed Profiles). Appends the records to the TARGET table `sampling` (non-spatial table). Options: `-update -append -nln sampling -nlt NONE -unsetFid`. |
| 125 | Find Datastreams for Samples of Observed Profiles | Execute SQL | `Observed profile samples enabled` | 94, 100, 124 | Reads `input1` = SOURCE `datastream`; `input2` = TARGET `datastream`; `input3` = SOURCE `sampling`; `input4` = SOURCE `profileelement`; `input5` = SOURCE `soilprofile`. Datastreams missing in the TARGET whose `guid_sample` is a sample, or whose `guid_profileelement` is a profile element, referenced by a SOURCE sampling record linked to an observed profile (`isderived = 0`). Fields: `DATASTREAM-FIELDS` + `guid_sample` (23 fields). |
| 126 | Append: Datastreams for Samples of Observed Profiles | Convert format (GDAL) | `Observed profile samples enabled` | 125 | Input: step 125 (Find Datastreams for Samples of Observed Profiles). Appends the records to the TARGET table `datastream` (non-spatial table). Options: `-update -append -nln datastream -nlt NONE -unsetFid`. |
| 127 | Filter Observations: Observed Profile Samples | Join attributes by field value | `Observed profile samples enabled` | 75, 125, 126 | Input layer: step 75 (Find Missing Observations). Join layer: step 125 (Find Datastreams for Samples of Observed Profiles). Match: `guid_datastream` (input) = `guid` (join layer). One-to-one (first match), non-matching records discarded. Fields to copy: empty entry; prefix `canc_`. The output schema is restored by the next Retain fields component. |
| 128 | Prepare Observations for Samples of Observed Profiles | Retain fields | `Observed profile samples enabled` | 127 | Input: step 127 (Filter Observations: Observed Profile Samples). Keeps only: `OBSERVATION-FIELDS` (11 fields). |
| 129 | Append: Observations for Samples of Observed Profiles | Convert format (GDAL) | `Observed profile samples enabled` | 128 | Input: step 128 (Prepare Observations for Samples of Observed Profiles). Appends the records to the TARGET table `observation` (non-spatial table). Options: `-update -append -nln observation -nlt NONE -unsetFid`. |

### Stage 19: Log export

The log is saved only when `Log folder provided` is true. The component depends on step 109 and on the branch only: it has no dependency on the components of stages 17 and 18.

| Step | Component | Type | Branch | Depends on | Details |
|------|-----------|------|--------|------------|---------|
| 130 | Save Execution Log | Save log to file | `Log folder provided` | 109 | Writes the Processing log to `<LOG_FOLDER>/copy_log_<yyyyMMdd_HHmmss>.txt` (plain text, not HTML). |


## Table-by-table reference

For each destination table, the table reports the match key used by the check component, the check and copy steps, the declared branches and the records that are appended. Tables that are written by several components (`soilplot`, `sample`, `sampling`, `datastream`, `observation`) appear once for each component.

| Table | Match key | Check step | Copy step | Declared branch(es) | Records appended |
|-------|-----------|------------|-----------|---------------------|------------------|
| `codelist` | `id` + `collection` | step 11 | step 12 | none (always executed) | All records missing in the TARGET. |
| `sampler` | `guid` | step 13 | step 14 | none (always executed) | All records missing in the TARGET. |
| `sampling_procedure` | `guid` | step 15 | step 16 | none (always executed) | All records missing in the TARGET. |
| `soilsite` | `guid` | step 17 | step 18 | `Soil Sites enabled` | All the soil sites missing in the TARGET. |
| `soilplot` | `guid` | step 19 | step 20 | `Observed Profiles enabled` | Soil plots missing in the TARGET that are the `location` of an observed profile of the SOURCE (not restricted to the profiles copied in this run). |
| `soilprofile` | `guid` | step 21 | step 23 | `Profiles enabled` | Missing profiles, filtered on `isderived` according to the selected profile groups (step 22). |
| `isderivedfrom` | `guid_base` + `guid_related` | step 24 | step 25 | `Both profile types enabled` | Missing links whose `guid_base` is a derived profile and whose `guid_related` is an observed profile, both already present in the TARGET. |
| `wrbqualifiergrouptype` | `guid` | step 29 | step 32 | `Profiles enabled` | Missing qualifier group types referenced by the links selected in step 28. |
| `wrbqualifiergroup_profile` | `guid_soilprofile` + `guid_wrbqualifiergrouptype` | step 26 | step 33 | `Profiles enabled` | Missing links whose `guid_soilprofile` is one of the profiles selected by step 22. |
| `othersoilnametype` | `guid` | step 34 | step 37 | `Profiles enabled` | All records missing in the TARGET: the input is the output of step 34; the join/retain components at steps 35–36 are not used as input of the copy. |
| `soilbody` | `guid` | step 38 | step 39 | `Soil Bodies enabled` | Missing soil bodies that have at least one non-null geometry in the SOURCE `soilbody_geom`. |
| `soilbody_geom` | `guid` | step 40 | step 41 | `Soil Bodies enabled` | All the geometry records missing in the TARGET. |
| `derivedprofilepresenceinsoilbody` | `guid_soilbody` + `guid_soilprofile` | step 42 | step 43 | `Soil Bodies enabled`, `Derived Profiles enabled` | Missing records that refer to a soil body having at least one non-null geometry in the SOURCE `soilbody_geom`. |
| `profileelement` | `guid` | step 44 | step 47 | `Profiles enabled` | Missing elements whose `ispartof` is one of the profiles selected by step 22. |
| `otherhorizon_profileelement` | `guid_profileelement` + `guid_otherhorizonnotationtype` | step 48 | step 51 | `Profiles enabled` | Missing links whose `guid_profileelement` is one of the elements selected in step 46. |
| `otherhorizonnotationtype` | `guid` | step 52 | step 55 | `Profiles enabled` | Missing notation types referenced by the links selected in step 50. |
| `faohorizonnotationtype` | `guid` | step 56 | step 59 | `Profiles enabled` | Missing notations whose `guid_profileelement` is one of the elements selected in step 46. |
| `observedproperty` | `guid` | step 60 | step 61 | none (always executed) | All records missing in the TARGET. |
| `sensor` | `guid` | step 62 | step 63 | none (always executed) | All records missing in the TARGET. |
| `observingprocedure` | `guid` | step 64 | step 65 | none (always executed) | All records missing in the TARGET. |
| `obsprocedure_obsdproperty` | `guid_observingprocedure` + `guid_observedproperty` | step 66 | step 67 | none (always executed) | All records missing in the TARGET. |
| `obsprocedure_sensor` | `guid_observingprocedure` + `guid_sensor` | step 68 | step 69 | none (always executed) | All records missing in the TARGET. |
| `thing` | `guid` | step 70 | step 71 | none (always executed) | All records missing in the TARGET. |
| `unitofmeasure` | `code` | step 72 | step 73 | none (always executed) | All records missing in the TARGET. |
| `soilderivedobject` | `guid` | step 76 | step 77 | `Derived Objects enabled` | Missing objects that have at least one non-null geometry in the SOURCE `soilderivedobject_geom`. |
| `soilderivedobject_geom` | `guid` | step 78 | step 79 | `Derived Objects enabled` | Missing non-null geometries whose parent object is already present in the TARGET (including objects that were in the TARGET before this run). |
| `isbasedonsoilderivedobject` | `guid_base` + `guid_related` | step 80 | step 81 | `Derived Objects enabled` | All records missing in the TARGET. |
| `isbasedonobservedsoilprofile` | `guid_soilderivedobject` + `guid_soilprofile` | step 82 | step 83 | `Derived Objects enabled`, `Observed Profiles enabled` | Missing links whose profile is an observed profile and whose derived object are both already present in the TARGET. |
| `isbasedonsoilbody` | `guid_soilderivedobject` + `guid_soilbody` | step 84 | step 85 | `Soil Bodies enabled`, `Derived Objects enabled` | All records missing in the TARGET. |
| `datastream` | `guid` | step 74 | step 88 | `Soil Sites enabled` | Missing datastreams whose `guid_soilsite` is one of the soil sites found missing in the TARGET by step 17. |
| `observation` | `guid` | step 75 | step 91 | `Soil Sites enabled` | Missing observations of the datastreams selected in step 87. |
| `datastream` | `guid` | step 74 | step 94 | `Profiles enabled` | Missing datastreams whose `guid_soilprofile` is one of the profiles selected by step 22. |
| `observation` | `guid` | step 75 | step 97 | `Profiles enabled` | Missing observations of the datastreams selected in step 93. |
| `datastream` | `guid` | step 74 | step 100 | `Profiles enabled` | Missing datastreams whose `guid_profileelement` is one of the elements selected in step 46. |
| `observation` | `guid` | step 75 | step 103 | `Profiles enabled` | Missing observations of the datastreams selected in step 99. |
| `datastream` | `guid` | step 74 | step 106 | `Derived Objects enabled` | Missing datastreams whose `guid_soilderivedobject` is one of the derived objects found missing in the TARGET by step 76. |
| `observation` | `guid` | step 75 | step 109 | `Derived Objects enabled` | Missing observations of the datastreams selected in step 105. |
| `sample` | `guid` | step 110 | step 111 | `Sample enabled` | Missing samples that are not linked to a profile element by any sampling record (including samples without sampling records). |
| `soilplot` | `guid` | step 112 | step 113 | `Sample enabled` | Soil plots missing in the TARGET that are referenced by the sampling records of the sample branch (their soil sites are not appended by this step). |
| `sampling` | `guid` | step 114 | step 115 | `Sample enabled` | Missing sampling records of those samples (located on a soil plot, without profile element). |
| `datastream` | `guid` | step 116 | step 117 | `Sample enabled` | Missing datastreams whose `guid_sample` is a sample not linked to profile elements (step 116). |
| `observation` | `guid` | step 75 | step 120 | `Sample enabled` | Missing observations of the datastreams selected in step 116. |
| `sample` | `guid` | step 121 | step 122 | `Observed profile samples enabled` | Missing samples linked, through a sampling record, to a profile element of an observed profile. |
| `sampling` | `guid` | step 123 | step 124 | `Observed profile samples enabled` | Missing sampling records linked to a profile element of an observed profile. |
| `datastream` | `guid` | step 125 | step 126 | `Observed profile samples enabled` | Missing datastreams linked to those samples (`guid_sample`) or to the profile elements (`guid_profileelement`) referenced by those sampling records. |
| `observation` | `guid` | step 75 | step 129 | `Observed profile samples enabled` | Missing observations of the datastreams selected in step 125. |

## Datastream and observation scope

Datastreams and observations are not selected independently: they are selected through the join components of stages 13-16 (for soil sites, profiles, profile elements and derived objects) and through the dedicated queries of stages 17 and 18 (for samples).

- A **datastream** whose FOI is a soil site, a profile, a profile element or a derived object is appended only if it is missing in the TARGET **and** its FOI is an entity selected in the same run: a soil site that was missing in the TARGET (step 86), a profile selected by the filter (step 92), a profile element selected for copy (step 98) or a soil derived object that was missing in the TARGET (step 104).
- An **observation** of those datastreams is appended only if it is missing in the TARGET **and** it belongs to a datastream appended in the same stage (step 89, step 95, step 101, step 107).
- A **datastream linked to a sample** is appended if it is missing in the TARGET and its FOI is a sample not linked to profile elements (step 116, `Sample enabled`), or if it is linked to a sample or to a profile element referenced by a sampling record of an observed profile (step 125, `Observed profile samples enabled`). These queries are not restricted to the samples appended in the same run. Their observations are appended only for the datastreams selected in the same stage (step 118, step 127).

> [!WARNING]
> As a consequence, new datastreams or new observations of a soil site, a profile, a profile element or a derived object that is already present in the TARGET are not appended, even if they are missing in the TARGET. They are therefore not synchronized by this model, unless the datastream is linked to a sample or to a profile element referenced by a sampling record of an observed profile.

## Execution scenarios

The table lists, for the most common selections, the branches that are true and the tables that are appended in addition to the ten tables that are always appended (`codelist`, `sampler`, `sampling_procedure`, `observedproperty`, `sensor`, `observingprocedure`, `obsprocedure_obsdproperty`, `obsprocedure_sensor`, `thing`, `unitofmeasure`). The `Log folder provided` branch depends only on `log_folder`. `datastream` and `observation` are appended according to the rules of *Datastream and observation scope*.

| Selection | Branches that are true (besides `Log folder provided`) | Tables appended, besides the always-appended tables |
|-----------|---------------------------------------------------------|---------------------------------------------------|
| No data group selected | — | — |
| Soil Sites only | `Soil Sites enabled` | `soilsite`, `datastream`, `observation` |
| Samples only | `Sample enabled` | `sample`, `soilplot`, `sampling`, `datastream`, `observation` |
| Observed profiles (with related samples) only | `Profiles enabled`, `Observed Profiles enabled`, `Observed profile samples enabled` | `soilplot`, `soilprofile`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `datastream`, `observation`, `sample`, `sampling` |
| Derived profiles only | `Profiles enabled`, `Derived Profiles enabled` | `soilprofile`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `datastream`, `observation` |
| Observed and derived profiles | `Profiles enabled`, `Both profile types enabled`, `Observed Profiles enabled`, `Derived Profiles enabled`, `Observed profile samples enabled` | `soilplot`, `soilprofile`, `isderivedfrom`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `datastream`, `observation`, `sample`, `sampling` |
| Soil Bodies only | `Soil Bodies enabled` | `soilbody`, `soilbody_geom` |
| Soil Bodies and derived profiles | `Profiles enabled`, `Soil Bodies enabled`, `Derived Profiles enabled` | `soilprofile`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `soilbody`, `soilbody_geom`, `derivedprofilepresenceinsoilbody`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `datastream`, `observation` |
| Soil Derived Objects only | `Derived Objects enabled` | `soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`, `datastream`, `observation` |
| Soil Derived Objects and observed profiles | `Profiles enabled`, `Derived Objects enabled`, `Observed Profiles enabled`, `Observed profile samples enabled` | `soilplot`, `soilprofile`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`, `isbasedonobservedsoilprofile`, `datastream`, `observation`, `sample`, `sampling` |
| Soil Derived Objects and Soil Bodies | `Soil Bodies enabled`, `Derived Objects enabled` | `soilbody`, `soilbody_geom`, `soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`, `isbasedonsoilbody`, `datastream`, `observation` |
| Soil Sites and Samples | `Soil Sites enabled`, `Sample enabled` | `soilsite`, `datastream`, `observation`, `sample`, `soilplot`, `sampling` |
| All data groups (default) | `Profiles enabled`, `Soil Sites enabled`, `Soil Bodies enabled`, `Derived Objects enabled`, `Both profile types enabled`, `Observed Profiles enabled`, `Derived Profiles enabled`, `Sample enabled`, `Observed profile samples enabled` | `soilsite`, `soilplot`, `soilprofile`, `isderivedfrom`, `wrbqualifiergrouptype`, `wrbqualifiergroup_profile`, `othersoilnametype`, `soilbody`, `soilbody_geom`, `derivedprofilepresenceinsoilbody`, `profileelement`, `otherhorizon_profileelement`, `otherhorizonnotationtype`, `faohorizonnotationtype`, `soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`, `isbasedonobservedsoilprofile`, `isbasedonsoilbody`, `datastream`, `observation`, `sample`, `sampling` |

## Consistency, assumptions, and points to consider

- **Schema.** The SOURCE and the TARGET must follow the DDL_SO_23 schema and contain the 33 tables handled by the model, with fields compatible with the explicit field lists of the queries. The model appends records; it does not create or modify the schema.
- **Duplicate prevention.** It depends on the key defined in each query. Most tables use `guid`; `codelist` uses `id` + `collection`; `unitofmeasure` uses `code`; the junction tables use pairs of foreign keys. A record whose key is already present in the TARGET is never appended, even if its other values differ.
- **Components without a declared branch.** 12 Find components (steps 11, 13, 15, 60, 62, 64, 66, 68, 70, 72, 74, 75) and 10 Append components (steps 12, 14, 16, 61, 63, 65, 67, 69, 71, 73) declare no branch and are always executed. In particular, the checks of `datastream` and `observation` (step 74, step 75) run whatever the selection, even when no datastream or observation is appended afterwards.
- **Branch declared on a different block.** Step 52 (`Find Missing Other Horizon Notations`) belongs to the profile workflow but declares `Soil Sites enabled`, while the components that use its output declare `Profiles enabled`.
- **Other soil names.** Step 37 takes the output of step 34 directly as input, so all the `othersoilnametype` records missing in the TARGET are appended, whatever the selected profiles. The components at steps 35 and 36 are executed, but their output is not used by a copy component; the field list of step 36 contains `othersoilname` twice and does not contain `othersoilname_class`.
- **Samples.** The split between the two sample branches follows the sampling records: the samples linked to a profile element are excluded from the `Sample enabled` branch (step 110) and are handled by the `Observed profile samples enabled` branch (step 121), so the two branches select disjoint sets of samples. The soil plots appended for samples (step 113) can refer to soil sites that are not appended by the model unless `Soil Sites enabled` is true or the sites are already in the TARGET. The general description of the model (the help text shown in QGIS) attributes to the *Include Sample* flag a wider dependency chain (samplers and sampling procedures, soil sites, profile elements and parent profiles) and states that the observed-profile sample branch is skipped when *Include Sample* is enabled: the samplers and sampling procedures are appended without any branch (stage 2), and the components of the model implement the configuration described in this document.
- **Append order.** The tables are appended in the order of the dependency chain, which does not always follow the order of the foreign keys: for example the links `otherhorizon_profileelement` (step 51) are appended before the `otherhorizonnotationtype` records they reference (step 55), and the soil plots of observed profiles (step 20) are appended without waiting for the soil sites.
- **Log export.** Step 130 depends only on step 109 and on the `Log folder provided` branch. It has no dependency on the components of stages 17 and 18, so the log may be written before those components have run.
- **Geometries.** Geometries are written as they are read. The geometry CRS of the Execute SQL components is the project CRS, except for the soil derived object geometries, which are read as `EPSG:3035` and written with `-nlt MULTIPOLYGON -a_srs EPSG:3035`; for the other spatial tables no reprojection option is passed to GDAL, so the SOURCE geometries are expected to be in the CRS of the TARGET layers.
- **Errors.** The option `-skipfailures` is not used: the model does not ask GDAL to skip records that cannot be appended.
- **Referential integrity** depends on the selected combination. The model handles explicitly some cases in which a relationship table would reference entities that are not available: `isderivedfrom` requires observed and derived profiles and appends only the links whose two profiles are in the TARGET; `isbasedonobservedsoilprofile` appends only the links whose profile and object are in the TARGET; `derivedprofilepresenceinsoilbody` requires derived profiles and Soil Bodies. Other references are not checked: for example `isbasedonsoilbody` appends all the missing links, and the soil site referenced by a soil plot is not checked.
- **No update, no delete.** The model does not update existing records that have different values and does not delete records from the TARGET. It is an incremental synchronization of missing records, not bidirectional replication or full data alignment.

## Recommended operating procedure

1. Confirm that the SOURCE and the TARGET use the same SoilWise schema version (DDL_SO_23) and that they contain the tables handled by the model.
2. Create a backup of the TARGET before the first run and after any modification to the model.
3. Enable only the data groups that are required. To preserve complete relationships, enable related groups together (observed and derived profiles; Soil Bodies and derived profiles; Soil Derived Objects with observed profiles and Soil Bodies; Soil Sites together with samples or observed profiles when the plots they use refer to sites that are not yet in the TARGET).
4. Set `log_folder` during testing and large-scale operations to retain an execution record.
5. After the execution, review the log, compare the number of appended records with the expectation and check for orphaned references in the relationship tables.

## Final summary

The model implements a three-stage pipeline: identification of missing records through SQL, selection of dependent records through joins and field retention, and writing to the TARGET through GDAL append operations. Ten conditional branches make the model configurable without duplicating complete workflows, but their effect must be interpreted through the dependencies declared by the individual components. The parameter selection determines not only which main entities are copied, but also which relationships, samples, datastreams and observations are appended: datastreams and observations of sites, profiles, profile elements and derived objects are transferred only together with the entities that are copied in the same run.
