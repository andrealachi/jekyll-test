# Sampling

## Definition

> *A **Sampling** is the act, or process, by which a sample is obtained: it applies a sampling procedure, possibly using a sampler, to create or transform one or more samples.*[^1][^2][^3]

In this model a Sampling links a **Sample** with the place where it was taken (a soil plot or a profile element), with the time of the sampling and, optionally, with the **Sampler** used and the **Sampling Procedure** followed.

## Location of a Sampling (SoilPlot vs ProfileElement)

Every Sampling refers to **one Sample** (`guid_sample`, mandatory) and is located either on a soil plot or on a profile element, **never on both**:

- **`locatedon` → `soilplot.guid`**: the sample was taken at a plot. The plot **must be of type "Sample"** (`http://inspire.ec.europa.eu/codelist/SoilPlotTypeValue/sample`); triggers reject any other plot type.
- **`guid_profileelement` → `profileelement.guid`**: the sample was taken from a layer or a horizon. The profile element **must belong to an observed soil profile** (`soilprofile.isderived = 0`): derived profiles cannot be sampled.

A `CHECK` constraint requires that exactly one of the two fields is populated. The Sampler (`guid_sampler`) and the Sampling Procedure (`guid_sampling_procedure`) are optional.

> [!NOTE]
> The consistency of these links is protected from the other side as well, by triggers defined on the related tables: a plot used by a Sampling must keep the type `Sample` (`soilplot`), an observed profile whose profile elements are referenced by a Sampling cannot be changed to derived (`soilprofile`), and a profile element referenced by a Sampling can only be moved to an observed profile (`profileelement`).

>[!WARNING]
> Records that do not comply with the defined constraints **shall be rejected by the system and shall not be persisted** in the GeoPackage.

[^1]: W3C/OGC — **Semantic Sensor Network Ontology (SSN)**, W3C Recommendation, SOSA/SSN core module (section on Samplings; definitions adapted).  
https://www.w3.org/TR/vocab-ssn/

[^2]: International Organization for Standardization (ISO) — **ISO 28258:2013, Soil quality — Digital exchange of soil-related data** (terms 3.24 and 3.25, clause 5.2; definitions adapted).  
https://www.iso.org/standard/44595.html

[^3]: Open Geospatial Consortium (OGC) — **SensorThings API 2.0 (23-019)**, Sampling part of the data model.  
https://docs.ogc.org/is/23-019/23-019.html

<p>&nbsp;</p>

<p>
  <img src="../assets/sampling.svg"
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

## Table: `sampling`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `samplingtime` | `DATETIME` | NOT NULL, DEFAULT strftime('%Y-%m-%dT%H:%M:%fZ', 'now') | The time of the Sampling, i.e. when the sample was taken. If not specified, it is set to the current date and time (UTC). |
| `locatedon` | `TEXT` | CHECK | Foreign key to the SoilPlot table, guid field. Plot where the sample was taken; it must be of type "Sample". Mutually exclusive with `guid_profileelement`. |
| `guid_sample` | `TEXT` | NOT NULL | Foreign key to the Sample table, guid field. |
| `guid_sampler` | `TEXT` |  | Foreign key to the Sampler table, guid field. |
| `guid_sampling_procedure` | `TEXT` |  | Foreign key to the Sampling Procedure table, guid field. |
| `guid_profileelement` | `TEXT` | CHECK | Foreign key to the ProfileElement table, guid field. Layer or horizon (of an observed soil profile) from which the sample was taken. Mutually exclusive with `locatedon`. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |

> [!NOTE]
> The `CHECK` constraint on **`locatedon`** and **`guid_profileelement`** requires that **exactly one** of the two fields is NOT NULL.

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **samplingguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **samplingguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Relationships (as child)
- `sampling.guid_profileelement` → `profileelement.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `profileelement` cascades to `sampling`.
- `sampling.guid_sample` → `sample.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `sample` cascades to `sampling`.
- `sampling.locatedon` → `soilplot.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `soilplot` cascades to `sampling`.
- `sampling.guid_sampling_procedure` → `sampling_procedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `sampling_procedure` cascades to `sampling`.
- `sampling.guid_sampler` → `sampler.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `sampler` cascades to `sampling`.

### Referenced by (as parent)
- None

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_sampling_guid_sample` | No | `guid_sample` | `c` | No |
| `idx_sampling_guid_sampler` | No | `guid_sampler` | `c` | No |
| `idx_sampling_guid_sampling_procedure` | No | `guid_sampling_procedure` | `c` | No |
| `idx_sampling_guid_profileelement` | No | `guid_profileelement` | `c` | No |
| `idx_sampling_locatedon` | No | `locatedon` | `c` | No |
| `sqlite_autoindex_sampling_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `samplingguid` / `samplingguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID at insert when missing (NULL or empty); prevent changes later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`

#### `i_check_sampling_soilplottype` / `u_check_sampling_soilplottype`
**When they run:** BEFORE INSERT / BEFORE UPDATE OF `locatedon`

**What they do:** If `locatedon` is provided, verify that the linked `soilplot` has `soilplottype = 'http://inspire.ec.europa.eu/codelist/SoilPlotTypeValue/sample'`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `The linked SoilPlot must be of type "Sample". Otherwise, link the Sample to the corresponding layer or horizon in the SoilProfile.`

#### `i_check_sampling_observed_profile` / `u_check_sampling_observed_profile`
**When they run:** BEFORE INSERT / BEFORE UPDATE OF `guid_profileelement`

**What they do:** If `guid_profileelement` is provided, verify that the linked `profileelement` belongs (through `profileelement.ispartof`) to an **observed** `soilprofile` (`isderived = 0`).

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Table sampling: the selected ProfileElement must belong to an Observed SoilProfile (isderived = 0).`
