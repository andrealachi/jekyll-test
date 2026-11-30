# Soil Plot

## Definition

> “*Is the location of a specific soil investigation.*”[^1]
[^1]: European Commission – Joint Research Centre (JRC),  
**INSPIRE Data Specification on Soil – Technical Guidelines**,  
D2.8.III.3.  
https://inspire-mif.github.io/technical-guidelines/data/so/dataspecification_so.pdf

<p>&nbsp;</p>

<p>
  <img src="../assets/soilplot.svg"
     alt="TABELLA SOILSITE EXP"
     align="left"
     width="420">
 <!--
  <strong>TABELLA SOILSITE EXP</strong><br>
   Lorem Ipsum.
 -->
</p>

<br clear="all">
<p>&nbsp;</p>

## Table: `soilplot`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | Primary Key of the Table. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `soilplotlocation` | `POINT` | NOT NULL | Geometry. |
| `inspireid_localid` | `TEXT` |  | A local identifier, assigned by the data provider. The local identifier is unique within the namespace, that is no other spatial object carries the same unique identifier. |
| `inspireid_namespace` | `TEXT` |  | Namespace uniquely identifying the data source of the spatial object. |
| `inspireid_versionid` | `TEXT` |  | The identifier of the particular version of the spatial object, with a maximum length of 25 characters. If the specification of a spatial object type with an external object identifier includes life-cycle information, the version identifier is used to distinguish between the different versions of a spatial object. Within the set of all versions of a spatial object, the version identifier is unique. |
| `soilplottype` | `TEXT` | NOT NULL | Type of the soil plot. Coded field: the value must belong to the `SoilPlotTypeValue` codelist (see *Coded Fields*). |
| `beginlifespanversion` | `DATETIME` | NOT NULL, DEFAULT strftime('%Y-%m-%dT%H:%M:%fZ', 'now'), CHECK | Date and time at which this version of the spatial object was inserted or changed in the spatial data set. |
| `endlifespanversion` | `DATETIME` | CHECK | Date and time at which this version of the spatial object was superseded or retired in the spatial data set. |
| `locatedon` | `TEXT` |  | Foreign key to the SoilSite table, guid field. |

> [!NOTE]
> The `CHECK` constraint on `endlifespanversion` requires it to be NULL or not earlier than `beginlifespanversion` (`beginlifespanversion <= endlifespanversion`).

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **soilplotguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **soilplotguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Coded Fields

The **`soilplottype`** field is a **coded field** (*codelist-based attribute*), meaning that it can only contain values belonging to a predefined **codelist**, in accordance with the INSPIRE specifications.


> [!WARNING]
> Any attempt to insert a value that is not included in the corresponding codelist is considered **invalid** by the system and will result in the **failure of the data insertion operation**.

#### Codelist Definition

The complete list of allowed codes is stored in the **codelist table**.  
The associated [documentation](codelist.md), provides a detailed description of:

- which codes are available (codelist URL),
- the database tables to which each codelist applies,
- the fields for which each code is valid,

in accordance with the adopted conceptual model.

#### Validation and Data Entry

The semantic and syntactic validation of the inserted values is enforced at the database level through dedicated **control triggers** (i_soilplottype/u_soilplottype), ensuring compliance with the defined codelists.

> [!IMPORTANT]
>During data entry via the **QGIS interface**, users are supported by **dropdown menus** that display only the valid codes for the selected field.

> [!NOTE]
>This mechanism **reduces the risk of data entry errors** and guarantees alignment with the constraints imposed by the INSPIRE codelists.

### Relationships (as child)
- `soilplot.locatedon` → `soilsite.guid` (**ON UPDATE** CASCADE, **ON DELETE** NO ACTION)

### Referenced by (as parent)
- `sampling.locatedon` → `soilplot.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
- `soilprofile.location` → `soilplot.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_soilplot_locatedon` | No | `locatedon` | `c` | No |
| `sqlite_autoindex_soilplot_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `soilplotguid`
**When it runs:** AFTER INSERT

**What it does:** Generates a UUID v4 when `NEW.guid` is NULL or empty.

**If the check passes:** Assigns the GUID.

**If the check fails:** No failure path.

#### `soilplotguidupdate`
**When it runs:** BEFORE UPDATE OF `guid`

**What it does:** Prevents changing `guid` by comparing new vs old.

**If the check passes:** Update proceeds.

**If the check fails:** Aborts with: `Cannot update guid column.`

#### `i_soilplottype` / `u_soilplottype`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Validate that `soilplottype` exists in `codelist.id` with `collection = 'SoilPlotTypeValue'`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Table soilplot: Invalid value for soilplottype. Must be present in id of  soilplottypevalue codelist.` (insert) or `Table soilplot: Invalid value for soilplottype. Must be present in id of soilplottypevalue codelist.` (update).

#### `u_prevent_invalid_sampling_soilplottype`
**When it runs:** BEFORE UPDATE OF `soilplottype`

**What it does:** If the plot is used as the location of at least one `sampling` record (`sampling.locatedon = OLD.guid`), the new `soilplottype` must be `http://inspire.ec.europa.eu/codelist/SoilPlotTypeValue/sample`.

**If the check passes:** Update proceeds.

**If the check fails:** Aborts with: `Cannot change SoilPlot type: the SoilPlot is used as the location of one or more Sampling records.`

#### `u_begin_today_soilplot`
**When it runs:** AFTER UPDATE OF `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `soilplottype`, `endlifespanversion`

**What it does:** If the plot is still active (future/NULL end), refreshes `beginlifespanversion` to **now**.

**If the check passes:** Timestamp is refreshed.

**If the check fails:** No failure path.

#### `u_begin_today_soilplot_error`
**When it runs:** AFTER UPDATE OF `inspireid_localid`, `inspireid_namespace`, `inspireid_versionid`, `soilplottype`, `endlifespanversion`

**What it does:** Blocks edits when `endlifespanversion` lies in the **past**.

**If the check passes:** Update continues.

**If the check fails:** Aborts with: `If you change record endlifespanversion must be greater than today`.



---
<a id="soilprofile"></a>
