# Sample

## Definition

> *A **Sample** is a feature that is intended to be representative of a Feature of Interest on which Observations are made. It is the result of an act of Sampling, and it mainly serves the observation process.*[^1]

In ISO 28258 a sample is the material (solid, liquid, gaseous or living) extracted from the soil, or from related media such as soil solution or soil air, in order to be described or analysed. In the ISO 28258 soil model the sample is represented by the `SoilSpecimen` feature type, a specialisation of the ISO 19156 specimen: it can be taken from a Site, a Plot, a Profile or a Profile Element, and its depth is one of its observable properties.[^2][^3]

> [!NOTE]
> A Sample can be the **Feature of Interest** of a Datastream (`datastream.guid_sample`). The act that produced the Sample, together with its location, is described by the `sampling` table.

[^1]: W3C/OGC — **Semantic Sensor Network Ontology (SSN)**, W3C Recommendation, SOSA/SSN core module (section on Samplings; definitions adapted).  
https://www.w3.org/TR/vocab-ssn/

[^2]: International Organization for Standardization (ISO) — **ISO 28258:2013, Soil quality — Digital exchange of soil-related data** (terms 3.24 and 3.25, clause 5.2; definitions adapted).  
https://www.iso.org/standard/44595.html

[^3]: Open Geospatial Consortium (OGC) — **SensorThings API 2.0 (23-019)**, Sampling part of the data model.  
https://docs.ogc.org/is/23-019/23-019.html

<p>&nbsp;</p>

<p>
  <img src="../assets/sample.svg"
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

## Table: `sample`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `name` | `TEXT` |  | A property provides a label for Sample entity, commonly a descriptive name. |
| `sampledepthrange_uppervalue` | `INTEGER` | CHECK | Upper limit of the depth range from which the sample was taken. |
| `sampledepthrange_lowervalue` | `INTEGER` | CHECK | Lower limit of the depth range from which the sample was taken. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |

> [!NOTE]
> The `CHECK` constraint on `sampledepthrange_uppervalue` and `sampledepthrange_lowervalue` requires that, when both are provided, `sampledepthrange_lowervalue` is **greater than** `sampledepthrange_uppervalue` (depth increases downward). Each of the two values can be NULL.

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **sampleguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **sampleguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Relationships (as child)
- None

### Referenced by (as parent)
- `datastream.guid_sample` → `sample.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
- `sampling.guid_sample` → `sample.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `sqlite_autoindex_sample_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `sampleguid` / `sampleguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID at insert when missing (NULL or empty); prevent changes later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`
