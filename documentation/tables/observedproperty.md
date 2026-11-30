# Observed Property

## Definition

> *An ObservedProperty is a property of a Feature that is being observed by a Sensor, such as temperature, humidity, population count or color. It should be uniquely identified by its definition, which should point to an external vocabulary by means of a URL, URI or DID.* [^1]

> [^1]: Hylke van der Schaaf — **Open Geospatial Consortium (OGC)**,  
> **SensorThings API 2.0 (23-019)** *(DRAFT)*,  
> version 23-019.  
> https://hylkevds.github.io/23-019/23-019.html


<p>&nbsp;</p>

<p>
  <img src="../assets/observedproperty.svg"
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

## Table: `observedproperty`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | UNIQUE, CHECK | Unique identifier of the ObservedProperty. When provided, it must be a well-formed URI (see note below). |
| `name` | `TEXT` | NOT NULL | A property provides a label for ObservedProperty entity, commonly a descriptive name. |
| `definition` | `TEXT` | NOT NULL, CHECK | The URI of the ObservedProperty. Dereferencing this URI SHOULD result in a representation of the definition of the ObservedProperty. The definition SHOULD be unique in a service. It must be a well-formed URI (see note below). |
| `description` | `TEXT` |  | A description about the ObservedProperty. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |
| `source` | `TEXT` | NOT NULL, DEFAULT 'Local' | Indicate the origin of the data. In the case of the insertion of new properties by the user, these will be marked with the label «Local». |

> [!NOTE]
> `CHECK` constraints on **`guid`** and **`definition`**: when the value is not NULL, it must be a well-formed URI, that is: a text without leading/trailing spaces and without any whitespace character (space, TAB, LF, CR), starting with the scheme `http://`, `https://` or `ftp://` (case-insensitive), followed by a non-empty authority (host) that does not end with a dot.


### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which is the identifier of the observed property and is declared `UNIQUE`. In this table the GUID is **not** a generated UUID: it is not declared NOT NULL, but it is subject to a `CHECK` constraint that requires it, when provided, to be a well-formed URI (`http`, `https` or `ftp`). No trigger is defined on this table, so the GUID is **not** generated automatically and the value must be supplied at insertion.

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field. Since those foreign keys are declared with `ON UPDATE CASCADE`, a change of the GUID is propagated to the referencing tables.

> [!NOTE]
> **GUID management** for this table is **not** handled by database triggers: the GUID (a URI) must be provided by the user at the time of record insertion.

### Relationships (as child)
- None

### Referenced by (as parent)
- `datastream.guid_observedproperty` → `observedproperty.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
- `obsprocedure_obsdproperty.guid_observedproperty` → `observedproperty.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `sqlite_autoindex_observedproperty_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
- None
