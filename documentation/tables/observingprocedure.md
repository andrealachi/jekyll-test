# Observing Procedure

## Definition

> *An **Observing Procedure** describes the method, process, or operational setup used to produce an observation. It defines *how* an observation is carried out. By providing explicit information on the observation method, the observing procedure ensures traceability, interpretability, and interoperability of observation results.*
<p>&nbsp;</p>

<p>
  <img src="../assets/observingprocedure.svg"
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

## Table: `observingprocedure`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | NOT NULL, UNIQUE, CHECK | Unique identifier of the Observing Procedure. It must be a well-formed URI (see note below). |
| `name` | `TEXT` | NOT NULL | A property provides a label for Observing Procedure entity, commonly a descriptive name. |
| `definition` | `TEXT` | CHECK | The URI linking the Observing Procedure to an external definition. Dereferencing this URI SHOULD result in a representation of the definition of the Observing Procedure. |
| `description` | `TEXT` |  | This is a short description of the corresponding Observing Procedure entity. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |

> [!NOTE]
> `CHECK` constraints on **`guid`** and **`definition`**: when not NULL, it must be a well-formed URI, that is: a text without leading/trailing spaces and without any whitespace character (space, TAB, LF, CR), starting with the scheme `http://`, `https://` or `ftp://` (case-insensitive), followed by a non-empty authority (host) that does not end with a dot.

### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which is the identifier of the observing procedure. It is declared `NOT NULL` and `UNIQUE` and it is subject to a `CHECK` constraint that requires it to be a well-formed URI (`http`, `https` or `ftp`). In this table the GUID is **not** a generated UUID: no trigger is defined on this table, so the GUID is **not** generated automatically and the value must be supplied at insertion.

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field. Since those foreign keys are declared with `ON UPDATE CASCADE`, a change of the GUID is propagated to the referencing tables.

> [!NOTE]
> **GUID management** for this table is **not** handled by database triggers: the GUID (a URI) must be provided by the user at the time of record insertion.


### Relationships (as child)
- None

### Referenced by (as parent)
- `datastream.guid_observingprocedure` → `observingprocedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** SET NULL)
- `obsprocedure_obsdproperty.guid_observingprocedure` → `observingprocedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
- `obsprocedure_sensor.guid_observingprocedure` → `observingprocedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `sqlite_autoindex_observingprocedure_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
- None

---
<a id="obsprocedure_obsdproperty"></a>
