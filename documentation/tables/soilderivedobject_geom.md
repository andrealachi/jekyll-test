# Soil Derived Object Geom

## Definition

> *The **`soilderivedobject_geom`** table is used to store the **geometric representation of soil derived objects**. Geometry management is intentionally separated from the `soilderivedobject` table in order to provide greater flexibility in spatial representation.
By decoupling geometry from soil derived object attributes, this design allows a single soil derived object to be associated with **one or more geometries** (MULTIPOLYGON), without duplicating the attribute data of the object.*

<p>&nbsp;</p>

<p>
  <img src="../assets/soilderivedobject_geom.svg"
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

## Table: `soilderivedobject_geom`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | Primary Key of the Table. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `geometry` | `MULTIPOLYGON` | NOT NULL | Geometry. |
| `guid_soilderivedobject` | `TEXT` | NOT NULL | Foreign key to the SoilDerivedObject table, guid field. |

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **soilderivedobject_geomguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **soilderivedobject_geomguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.


### Relationships (as child)
- `soilderivedobject_geom.guid_soilderivedobject` → `soilderivedobject.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `soilderivedobject` cascades to `soilderivedobject_geom`.

### Referenced by (as parent)
- None

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_soilderivedobject_geom_parent` | No | `guid_soilderivedobject` | `c` | No |
| `sqlite_autoindex_soilderivedobject_geom_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `soilderivedobject_geomguid` / `soilderivedobject_geomguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID when missing (NULL or empty) at insert; prevent changes later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`


