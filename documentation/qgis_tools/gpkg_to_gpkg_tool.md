# Incremental GeoPackage Data Transfer

## Introduction

**GpkgToGpkg** (shown in QGIS as **Append Missing GeoPackage Records - SO23**) is a QGIS Processing model designed to transfer data from a source GeoPackage, referred to as the **SOURCE**, to a destination GeoPackage, referred to as the **TARGET**.

During execution, the model compares the tables contained in the two GeoPackages and identifies records that are available in the SOURCE but are not yet present in the TARGET. Only the missing records are appended to the destination GeoPackage.

The comparison is primarily based on the `guid` field, which is used as a unique identifier. For some junction tables, the comparison is instead based on a combination of multiple fields. This approach allows the model to be run repeatedly on the same datasets while reducing the risk of creating duplicate records.

The model therefore performs an **incremental synchronization**:

- it appends missing records to the TARGET;
- it does not overwrite existing tables;
- it does not update records that already have the same key;
- it does not delete records from the TARGET;
- it does not modify the source GeoPackage.

The model has a modular structure. In addition to the required parameters, users can select which data groups should be transferred, choosing among Soil Sites, Samples, observed Soil Profiles (together with their related Samples), derived Soil Profiles, Soil Bodies, and Soil Derived Objects.

This selection is managed through QGIS **Conditional Branch** algorithms. Based on the enabled parameters, the model runs only the required workflow sections, including the associated descriptive tables, relationships, datastreams, and observations.

> [!IMPORTANT]
> The TARGET GeoPackage must already exist and must use a structure that is compatible with the SOURCE. In particular, it must contain the tables expected by the model.


## Opening the Model Execution Dialog

Double-click **Append Missing GeoPackage Records - SO23** in the Processing Toolbox, or click the **Run button** in the Model Designer.

<p>
    <a href="../assets/gtg_02.webp" target="_blank">
    <img src="../assets/gtg_02.webp"
         alt="Fig.2" align="left" width="500">
  </a>
QGIS opens the model execution dialog. In this dialog, specify: <br>
<br>
① The <strong>source</strong> GeoPackage. <br>
② The <strong>target</strong> GeoPackage. <br>
③ The optional <strong>log</strong> folder. <br>
④ The <strong>data groups</strong> to be copied. <br>
⑤ The right-hand side of the dialog also contains the model <strong>help</strong> panel. This panel provides a brief description of the tool and explains the purpose of the available parameters.<br>
<br>
⑥ Click the <strong>RUN</strong> button to execute the model
</p>
<br clear="all"><br> 


# Configuring the Parameters

## Main Parameters

### Source GeoPackage

The **Source GeoPackage** parameter identifies the source dataset. It is required.

This is the database from which the model reads the records that must be checked and, when necessary, copied.

The SOURCE:

- is accessed for reading only and is never modified;
- contains the data to be transferred;
- must include the tables expected by the model, with the same structure as the TARGET.

To set this parameter, select the source file with the `.gpkg` extension.

### Target GeoPackage

The **Target GeoPackage** parameter identifies the destination dataset. It is required.

The model compares the SOURCE tables with the corresponding TARGET tables and appends only the records that are missing from the TARGET.

The TARGET must:

- exist before the model is run;
- have a structure consistent with the SOURCE;
- contain the tables required by the model;
- be writable;
- not be locked by another application.

If a record with the same key is already present in the TARGET, it is not copied again, and it is not updated either, even if its values in the SOURCE are different.

> [!WARNING]
> The model does not create a complete copy of the SOURCE file and does not automatically create the full TARGET schema. Its purpose is to append missing records to a target GeoPackage that has already been prepared.

> [!TIP]
> Make a backup copy of the TARGET before running the model.

### Log Folder

The **Log Folder (optional)** parameter identifies the directory in which the execution log will be saved.

The log can be used to:

- verify the outcome of the processing operation;
- investigate errors;
- review which algorithms were executed;
- retain an audit trail of the operation;
- document processing runs involving large datasets.

If a valid folder is selected, at the end of the run the model saves the QGIS Processing log in that folder, in a text file whose name contains the date and time of the run, for example `copy_log_20261201_143015.txt`.

If the parameter is left empty:

- data transfer is still performed;
- no log file is created.


## Data Selection Parameters

The following six check boxes allow the transfer to be restricted to specific data groups. **All of them are enabled by default.**

They can be enabled individually or in combination. The selected combination determines which sections of the model are executed.

> [!NOTE]
> In QGIS these check boxes are defined as *advanced* parameters: if you do not see them in the dialog, expand the **Advanced Parameters** section.

> [!IMPORTANT]
> Three rules apply to every combination:
>
> 1. A data group is copied **only if its check box is enabled**. Disabling a check box never removes anything from the TARGET.
> 2. Some tables are **always** updated, whatever the selection (see *Tables Copied Regardless of the Selection*).
> 3. **Datastreams and observations are copied together with the entity they belong to** (see *How Datastreams and Observations Are Selected*).

### Include Soil Sites

The **Include Soil Sites** parameter controls the transfer of data related to Soil Sites.

#### When the parameter is enabled

The model copies:

- records from the `soilsite` table that are not already present in the TARGET, with their geometry;
- datastreams associated with the Soil Sites that are copied in this run;
- observations linked to those datastreams.

#### When the parameter is disabled

The model does not copy:

- `soilsite` records;
- datastreams linked to Soil Sites;
- observations associated with those datastreams.

Disabling this parameter does not prevent other selected data groups from being processed.

> [!NOTE]
> Soil Plots refer to a Soil Site. The Soil Plots copied together with observed profiles or with samples are copied as they are: the Soil Sites they refer to are **not** copied by those parameters. Make sure that these Soil Sites are already in the TARGET, or enable **Include Soil Sites** as well.

### Include Sample

The **Include Sample** parameter controls the transfer of samples that are **not** linked to a profile element. (Samples taken on profile elements of observed profiles are controlled by **Include Observed Soil Profiles and related Samples**.)

#### When the parameter is enabled

The model copies:

- the samples (`sample`) that are not yet in the TARGET and are not linked to a profile element by any sampling record (samples without any sampling record are included);
- the sampling records (`sampling`) of those samples, located on a Soil Plot;
- the Soil Plots (`soilplot`) that those sampling records refer to, when they are not yet in the TARGET;
- the datastreams, not yet in the TARGET, whose Feature of Interest is a sample that is not linked to a profile element;
- the observations of those datastreams.

The Soil Sites of the copied Soil Plots, profile elements and profiles are not copied by this parameter.

#### When the parameter is disabled

The model does not copy the samples, sampling records, Soil Plots, datastreams and observations listed above.

> [!NOTE]
> Samplers and sampling procedures are copied **whatever the selection**: they do not depend on this parameter.

### Include Observed Soil Profiles and related Samples

The **Include Observed Soil Profiles and related Samples** parameter controls the transfer of observed Soil Profiles and of the samples taken on their profile elements.

Observed profiles are identified by the following condition:

```text
isderived = 0
```

#### When the parameter is enabled

The model copies:

- observed Soil Profiles that are not yet in the TARGET;
- the Soil Plots that are the location of an observed profile and are not yet in the TARGET;
- the Profile Elements (horizons and layers) of the copied profiles;
- the descriptive and classification data of the copied profiles and elements: FAO horizon notations, other horizon notations and their links, WRB qualifier groups and their links;
- the records of `othersoilnametype` that are not yet in the TARGET (all of them, not only those of the copied profiles);
- datastreams related to the copied profiles and profile elements;
- observations linked to those datastreams;
- **the related samples**: the samples linked, through a sampling record, to a profile element of an observed profile, together with their sampling records, the datastreams linked to those samples or to the sampled profile elements, and the observations of those datastreams;
- the relationship with derived profiles (`isderivedfrom`), when **Include Derived Soil Profiles** is also enabled;
- the relationship with Soil Derived Objects (`isbasedonobservedsoilprofile`), when **Include Soil Derived Objects** is also enabled.

#### When the parameter is disabled

Profiles where `isderived = 0` are not appended to the TARGET, Soil Plots of observed profiles are not copied, and the related samples are not copied.

The relationships that require observed profiles (`isderivedfrom`, `isbasedonobservedsoilprofile`) are also skipped.

> [!NOTE]
> The profile-related tables (profile elements, classifications, datastreams and observations) are processed when **at least one** of the two profile check boxes is enabled. If only **Include Derived Soil Profiles** is enabled, they are processed for derived profiles only.

### Include Derived Soil Profiles

The **Include Derived Soil Profiles** parameter controls the transfer of derived Soil Profiles.

Derived profiles are identified by the following condition:

```text
isderived = 1
```

#### When the parameter is enabled

The model copies:

- derived Soil Profiles that are not yet in the TARGET;
- the Profile Elements of the copied profiles;
- the same descriptive and classification data listed for observed profiles;
- datastreams related to the copied profiles and profile elements, and the linked observations;
- the relationship with observed profiles (`isderivedfrom`), when **Include Observed Soil Profiles and related Samples** is also enabled;
- the presence of derived profiles in Soil Bodies (`derivedprofilepresenceinsoilbody`), when **Include Soil Bodies** is also enabled.

Soil Plots are not copied by this parameter, because derived profiles have no point location.

#### When the parameter is disabled

Profiles where `isderived = 1` are not appended to the TARGET.

Relationships that require derived profiles (`isderivedfrom`, `derivedprofilepresenceinsoilbody`) are also not copied.

### Relationship Between Observed and Derived Profiles

When both of the following parameters are enabled:

- **Include Observed Soil Profiles and related Samples**;
- **Include Derived Soil Profiles**;

the model also enables the transfer of the `isderivedfrom` table.

This table represents the relationship between a derived profile and the observed profile from which it was derived.

The relationship is copied only when both profile groups are selected, and only for the links whose two profiles are already in the TARGET. This prevents the TARGET from receiving a relationship that points to a profile that has not been included.

The possible combinations are therefore:

- **observed profiles only:** `isderivedfrom` is not copied;
- **derived profiles only:** `isderivedfrom` is not copied;
- **observed and derived profiles:** both groups and `isderivedfrom` are copied;
- **neither group selected:** no profile-related table is copied (the Soil Profile workflow is not executed).

### Include Soil Bodies

The **Include Soil Bodies** parameter controls the transfer of data related to Soil Bodies.

#### When the parameter is enabled

The model copies:

- the records from the `soilbody` table that are not yet in the TARGET and **have at least one geometry** in the SOURCE;
- the geometries stored in `soilbody_geom` that are not yet in the TARGET;
- `derivedprofilepresenceinsoilbody` (for Soil Bodies that have a geometry), when **Include Derived Soil Profiles** is also enabled;
- `isbasedonsoilbody`, when **Include Soil Derived Objects** is also enabled.

#### When the parameter is disabled

The model does not copy:

- Soil Body records;
- their geometries;
- relationships that depend on the presence of Soil Bodies (`derivedprofilepresenceinsoilbody`, `isbasedonsoilbody`).

This parameter can be combined with **Include Derived Soil Profiles** and **Include Soil Derived Objects** to preserve relationships between the corresponding domains.

### Include Soil Derived Objects

The **Include Soil Derived Objects** parameter controls the transfer of Soil Derived Objects.

#### When the parameter is enabled

The model copies:

- the records from the `soilderivedobject` table that are not yet in the TARGET and **have at least one geometry** in the SOURCE;
- their geometries (`soilderivedobject_geom`), when they are not yet in the TARGET and the derived object is in the TARGET;
- the records of the `isbasedonsoilderivedobject` relationship table that are not yet in the TARGET;
- datastreams linked to the Soil Derived Objects copied in this run;
- observations associated with those datastreams;
- `isbasedonobservedsoilprofile`, when **Include Observed Soil Profiles and related Samples** is also enabled (only for links whose profile and derived object are in the TARGET);
- `isbasedonsoilbody`, when **Include Soil Bodies** is also enabled.

#### When the parameter is disabled

The model does not copy:

- Soil Derived Objects and their geometries;
- their related datastreams;
- linked observations;
- relationships that depend on the presence of Soil Derived Objects.


## Tables Copied Regardless of the Selection

The following reference tables are updated **every time the model runs**, even if all the data selection check boxes are disabled. For each of them, the records that are missing from the TARGET are appended.

| Table | Content |
|-------|---------|
| `codelist` | Code lists used to validate coded values |
| `unitofmeasure` | Units of measure |
| `observedproperty` | Observed properties |
| `sensor` | Sensors |
| `observingprocedure` | Observing procedures |
| `obsprocedure_obsdproperty` | Allowed procedure and observed property pairs |
| `obsprocedure_sensor` | Procedure and sensor pairs |
| `thing` | Things |
| `sampler` | Samplers (devices, tools or agents used to take samples) |
| `sampling_procedure` | Sampling procedures |

> [!NOTE]
> These tables are copied in full (all the missing records), not only the records related to the selected data groups.


## Which Tables Are Copied: Summary

The table shows which check boxes make the model copy each group of tables.

| Tables | Soil Sites | Sample | Observed Profiles (+ samples) | Derived Profiles | Soil Bodies | Soil Derived Objects |
|--------|:----------:|:------:|:-----------------------------:|:----------------:|:-----------:|:--------------------:|
| Soil Sites (`soilsite`) | ✔ | | | | | |
| Soil Plots (`soilplot`) | | ✔ | ✔ | | | |
| Samples and sampling records (`sample`, `sampling`) | | ✔ | ✔ | | | |
| Soil Profiles (`soilprofile`) — only the selected type | | | ✔ | ✔ | | |
| Profile Elements (`profileelement`) | | | ✔ | ✔ | | |
| Horizon notations (`faohorizonnotationtype`, `otherhorizonnotationtype`, `otherhorizon_profileelement`) | | | ✔ | ✔ | | |
| WRB qualifiers (`wrbqualifiergrouptype`, `wrbqualifiergroup_profile`) | | | ✔ | ✔ | | |
| Other soil names (`othersoilnametype`) | | | ✔ | ✔ | | |
| Observed ↔ derived profiles (`isderivedfrom`) | | | ● | ● | | |
| Soil Bodies (`soilbody`, `soilbody_geom`) | | | | | ✔ | |
| Derived profiles in Soil Bodies (`derivedprofilepresenceinsoilbody`) | | | | ● | ● | |
| Soil Derived Objects (`soilderivedobject`, `soilderivedobject_geom`, `isbasedonsoilderivedobject`) | | | | | | ✔ |
| Derived objects ↔ observed profiles (`isbasedonobservedsoilprofile`) | | | ● | | | ● |
| Derived objects ↔ Soil Bodies (`isbasedonsoilbody`) | | | | | ● | ● |
| Datastreams and observations of Soil Sites | ✔ | | | | | |
| Datastreams and observations of samples | | ✔ | ✔ | | | |
| Datastreams and observations of profiles and profile elements | | | ✔ | ✔ | | |
| Datastreams and observations of Soil Derived Objects | | | | | | ✔ |

**Legend**

- **✔** the check box is enough to copy the table; when a row has several ✔, any one of them is enough.
- **●** the table is copied only when **all** the check boxes marked with ● in that row are enabled.
- The reference tables listed in the previous section are always copied.

> [!NOTE]
> The same table can receive different records from different check boxes. For example, `soilplot` receives the plots of observed profiles from **Include Observed Soil Profiles and related Samples** and the plots referenced by samples from **Include Sample**.


## Selecting Parameter Combinations

The parameters can be used independently, but some combinations preserve a more complete set of relationships. In every case the tables listed in *Tables Copied Regardless of the Selection* are also updated.

| What you want to copy | Enable | What is copied (in addition to the reference tables) |
|-----------------------|--------|------------------------------------------------------|
| Reference data only | nothing | Nothing else |
| Soil Sites | **Include Soil Sites** | Soil Sites, with their datastreams and observations |
| Samples | **Include Sample** | Samples not linked to profile elements, their sampling records, the Soil Plots they refer to, datastreams and observations |
| Observed Soil Profiles | **Include Observed Soil Profiles and related Samples** | Observed profiles, their Soil Plots, profile elements, classification data, datastreams and observations, and the samples taken on their profile elements (with sampling records, datastreams and observations) |
| Derived Soil Profiles | **Include Derived Soil Profiles** | Derived profiles, profile elements, classification data, datastreams and observations (no Soil Plots, no `isderivedfrom`) |
| Observed and derived Soil Profiles | **Include Observed Soil Profiles and related Samples** + **Include Derived Soil Profiles** | Both groups, with all the related data, and the `isderivedfrom` relationship |
| Soil Bodies | **Include Soil Bodies** | Soil Bodies that have a geometry, and their geometries |
| Soil Bodies and derived Soil Profiles | **Include Soil Bodies** + **Include Derived Soil Profiles** | Soil Bodies, derived profiles with their data, and the `derivedprofilepresenceinsoilbody` relationship |
| Soil Derived Objects | **Include Soil Derived Objects** | Soil Derived Objects that have a geometry, their geometries, the relationships between derived objects, datastreams and observations |
| Soil Derived Objects and observed Soil Profiles | **Include Soil Derived Objects** + **Include Observed Soil Profiles and related Samples** | The above, observed profiles with their data and samples, and the `isbasedonobservedsoilprofile` relationship |
| Soil Derived Objects and Soil Bodies | **Include Soil Derived Objects** + **Include Soil Bodies** | The above, Soil Bodies and the `isbasedonsoilbody` relationship |
| Everything (default) | All six check boxes | All the tables listed in this guide |

> [!TIP]
> To preserve all relationships between two domains, enable both relevant parameters. Otherwise, the model may omit the relationship table to avoid references to entities that are not present in the TARGET.

> [!TIP]
> Records that point to other records (for example, a Soil Plot refers to a Soil Site) are copied as they are: if the record they refer to is not already in the TARGET and is not copied in the same run, the reference will point to a missing record. Enable the related data groups together, or load them in a previous run.


## How Datastreams and Observations Are Selected

**Soil Sites, profiles, profile elements and derived objects.** Datastreams and observations are copied **together with the entity they refer to** (Feature of Interest), in the same run:

- a **datastream** is copied only if it is not yet in the TARGET **and** the entity it refers to is copied in this run;
- an **observation** is copied only if it is not yet in the TARGET **and** its datastream is copied in this run.

> [!WARNING]
> As a consequence, **new datastreams or new observations of a Soil Site, profile, profile element or derived object that is already in the TARGET are not transferred** by this model.
>
> *Example:* in the first run, Soil Site A is copied together with its datastreams and observations. Later, new observations are recorded for Soil Site A in the SOURCE. In the second run, Soil Site A is already in the TARGET, so it is not selected again and its new observations are not copied.

**Samples.** The datastreams whose Feature of Interest is a sample (and the datastreams of the profile elements on which a sample was taken, for observed profiles) are selected independently of the run in which the sample was copied: a datastream of a sample is copied if it is not yet in the TARGET, even if the sample was already there. The observations are copied only for the datastreams copied in the same run.

Datastreams and observations of a data group whose check box is disabled are never copied.


## What the Model Does Not Do

- It does **not update** records that are already in the TARGET, even if they have different values in the SOURCE.
- It does **not delete** records from the TARGET.
- It does **not modify** the SOURCE.
- It does **not create** the TARGET or its structure.
- It does **not check** that the records referenced by the copied records (for example, the Soil Site of a Soil Plot) are already in the TARGET.


## Before and After the Run

**Before running the model**

- make a backup copy of the TARGET;
- check that the SOURCE and the TARGET use the same structure;
- close the TARGET in any other application;
- enable the data groups you need, together with the related groups if you want to preserve the relationships;
- select a log folder if you want to keep a record of the run.

**After running the model**

- open the log file and check that no errors were reported;
- compare the number of records in the TARGET tables with what you expected;
- remember that the model can be run again on the same datasets: records already in the TARGET are not copied again.

> [!NOTE]
>  Refer to the [model's technical documentation](./gpkg_to_gpkg_documentation.md) for a detailed explanation of its internal structure and workflow logic.

