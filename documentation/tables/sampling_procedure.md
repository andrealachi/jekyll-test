# Sampling Procedure

## Definition

> *A **Sampling Procedure** describes the steps that a Sampler performs in order to extract a Sample from the feature that is being sampled, within a Sampling. It defines *how* a sample is obtained.*[^1][^4]

The same Sampling Procedure can be referenced by several Samplings (`sampling.guid_sampling_procedure`).[^2][^3]

[^1]: W3C/OGC — **Semantic Sensor Network Ontology (SSN)**, W3C Recommendation, SOSA/SSN core module (section on Samplings; definitions adapted).  
https://www.w3.org/TR/vocab-ssn/

[^2]: International Organization for Standardization (ISO) — **ISO 28258:2013, Soil quality — Digital exchange of soil-related data** (terms 3.24 and 3.25, clause 5.2; definitions adapted).  
https://www.iso.org/standard/44595.html

[^3]: Open Geospatial Consortium (OGC) — **SensorThings API 2.0 (23-019)**, Sampling part of the data model.  
https://docs.ogc.org/is/23-019/23-019.html

[^4]: Open Geospatial Consortium (OGC) — **Geotech Interoperability Experiment Engineering Report (24-008)**, concepts of the OGC Observations, Measurements and Samples (OMS) model.  
https://docs.ogc.org/per/24-008.html

<p>&nbsp;</p>

<p>
  <img src="../assets/sampling_procedure.svg"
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

## Table: `sampling_procedure`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `name` | `TEXT` | NOT NULL | A property provides a label for Sampling Procedure entity, commonly a descriptive name. |
| `definition` | `TEXT` |  | The URI linking the Sampling Procedure to an external definition. Dereferencing this URI SHOULD result in a representation of the definition of the Sampling Procedure. |
| `description` | `TEXT` |  | This is a short description of the corresponding Sampling Procedure entity. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **sampling_procedureguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **sampling_procedureguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Relationships (as child)
- None

### Referenced by (as parent)
- `sampling.guid_sampling_procedure` → `sampling_procedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `sqlite_autoindex_sampling_procedure_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `sampling_procedureguid` / `sampling_procedureguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID at insert when missing (NULL or empty); prevent changes later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`
