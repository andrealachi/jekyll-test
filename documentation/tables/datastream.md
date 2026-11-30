# Datastream
## Definition

> *A Datastream groups a collection of Observations into a time series measuring the same ObservedProperties by the same Sensor for the same Thing and the same FeatureOfInterest.* [^1]

> [^1]: Hylke van der Schaaf — **Open Geospatial Consortium (OGC)**,  
> **SensorThings API 2.0 (23-019)** *(DRAFT)*,  
> version 23-019.  
> https://hylkevds.github.io/23-019/23-019.html

# Rules Applied to Fields Describing ResultType
The JSON object `resultType` (SWE-Common AbstractDataComponent), which represents the formal description of the structure of the `result` attribute of observations in a Datastream, is managed by decomposing its fields within the `datastream` table. This approach enforces specific rules to ensure data consistency based on the type of result.

To simplify management, it has been defined that each Datastream can have only one result type (one-to-one relationship), avoiding the complexity of a one-to-many relationship as in OGC models. This choice allows mapping the fields directly into the `datastream` table.

Specifically, the fields **Label** and **Definition** are not duplicated in the `datastream` table because they are already defined in the `ObservedProperty` entity. Both are retrieved through the foreign key `guid_observedproperty` present in `datastream`:
- `label` corresponds to the `name` field of `ObservedProperty`.
- `definition` corresponds to the `definition` field of `ObservedProperty`.

Since both `guid_observedproperty` in `datastream` and the fields `name` and `definition` in `ObservedProperty` are mandatory, no data loss occurs, and it is always possible to correctly reconstruct the JSON `resultType` object.

## Allowed Values of ResultType are: (listed constraints of each Type)
1. **type = Quantity**
   - Required: `code_unitofmeasure` (unit of measure).
   - Forbidden: `codespace`.
   - Optional: `value_min` and `value_max`.
   - Additional constraint: if both are present, `value_max >= value_min`.

2. **type = Category**
   - Forbidden: `code_unitofmeasure`, `value_min`, and `value_max`.
   - Required: `codespace`.

3. **type = Boolean**
   - Forbidden: `code_unitofmeasure`, `codespace`, `value_min`, `value_max`.

4. **type = Text**
   - Forbidden: `code_unitofmeasure`, `codespace`, `value_min`, `value_max`.

5. **type = Count**
   - Forbidden: `code_unitofmeasure`, `codespace`.
   - Optional: `value_min` and `value_max`.
   - Additional constraints: if both are present, `value_max >= value_min`; if present, each bound must be integral in value (e.g. `3.0` is accepted).
<p>&nbsp;</p>

>[!CAUTION]
> A set of `CHECK` constraints defined on the `datastream` table, together with the triggers described below, ensures that the **ResultType** is populated in accordance with the rules described above, **preventing the insertion or update of records** that do not comply with those rules.

**Table-level `CHECK` constraints on `datastream`.** The following rules are enforced directly in the table definition:
- **Type and combinations:** `type` must be one of `Quantity`, `Category`, `Boolean`, `Count`, `Text`; `code_unitofmeasure`, `codespace`, `value_min` and `value_max` must be populated or empty according to the combinations listed above.
- **Bounds:** if both `value_min` and `value_max` are provided, `value_max >= value_min` (equal bounds are allowed); for `type = Count`, each provided bound must be integral in value.
- **Feature of interest:** exactly one among `guid_soilsite`, `guid_soilprofile`, `guid_profileelement`, `guid_soilderivedobject` and `guid_sample` must be populated.
- **Phenomenon time:** `phenomenontime_start` and `phenomenontime_end` must be either both NULL or both provided, with `phenomenontime_end >= phenomenontime_start`.
- **Result time:** `resulttime_start` and `resulttime_end` must be either both NULL or both provided, with `resulttime_end > resulttime_start`.
- **URI format:** when not NULL, `definition` and `codespace` must be well-formed URIs (text without leading/trailing spaces or whitespace characters, starting with `http://`, `https://` or `ftp://` (case-insensitive), followed by a non-empty authority that does not end with a dot).

## Phenomenon-time synchronization (`observation`)

**When they run:** `AFTER INSERT` / `AFTER UPDATE` / `AFTER DELETE` on the **`observation`** table.

**What they do:** whenever an observation is inserted, updated, or deleted, a set of triggers automatically recalculates the phenomenon time window of the related **`datastream`**, deriving it exclusively from the timestamps stored in the **`observation`** table. In particular:
- `datastream.phenomenontime_start = MIN(observation.phenomenontime_start)` across all related observations;
- `datastream.phenomenontime_end   = MAX(COALESCE(observation.phenomenontime_end, observation.phenomenontime_start))` across all related observations.

In this way, the `datastream` always reflects the **earliest** phenomenon start time and the **latest** phenomenon end time, as computed directly from the rows in the `observation` table.

**Outcome of the checks:** the triggers raise no application-level errors of their own and are solely responsible for **keeping the temporal fields of the `datastream` in sync** with the values stored in `observation`. The `UPDATE` they perform on `datastream` is however subject to the table-level `CHECK` on the phenomenon time (both fields NULL or both provided, with `phenomenontime_end >= phenomenontime_start`): an observation that would leave the datastream with an end earlier than its start (e.g. an observation whose `phenomenontime_end` precedes its `phenomenontime_start`, when it determines the datastream window) is rejected with a `CHECK constraint failed` error.

> [!NOTE]
> this mechanism is **fully automated**. No manual intervention is required, as the system transparently handles the **synchronisation of temporal attributes** based on the current set of observations.

>[!WARNING]
> Records that do not comply with the defined constraints **shall be rejected by the system and shall not be persisted** in the GeoPackage.


<p>
  <img src="../assets/datastream.svg"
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


## Table: `datastream`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `name` | `TEXT` | NOT NULL | A property provides a label for Datastream entity, commonly a descriptive name. |
| `definition` | `TEXT` | CHECK | The URI linking the Datastream to an external definition. Dereferencing this URI SHOULD result in a representation of the definition of the Datastream. |
| `description` | `TEXT` |  | The description of the Datastream entity. |
| `type` | `TEXT` | NOT NULL, CHECK | The type attribute defines the type of the result. Allowed values: `Quantity`, `Category`, `Boolean`, `Count`, `Text`. |
| `codespace` | `TEXT` | CHECK | The codespace defines the reference framework that specifies the set of valid values which can be used as results. It ensures that the meaning of each code is interpreted correctly within a given context. |
| `code_unitofmeasure` | `TEXT` | CHECK | Foreign key to the Unit Of Measure table, code field. |
| `value_min` | `REAL` | CHECK | The minimum value defines the lowest numerical limit allowed within the data domain.. |
| `value_max` | `REAL` | CHECK | The maximum value defines the highest numerical limit allowed within the data domain. |
| `phenomenontime_start` | `DATETIME` | CHECK | The start date of the temporal interval of the phenomenon times of all observations belonging to this Datastream. This is usually generated by the server. |
| `phenomenontime_end` | `DATETIME` | CHECK | The end date of the temporal interval of the phenomenon times of all observations belonging to this Datastream. This is usually generated by the server. |
| `resulttime_start` | `DATETIME` | CHECK | The start date of the temporal interval of the result times of all observations belonging to this Datastream. This is usually generated by the server. |
| `resulttime_end` | `DATETIME` | CHECK | The end date of the temporal interval of the result times of all observations belonging to this Datastream. This is usually generated by the server.. |
| `properties` | `TEXT` |  | mime type: 'application/json'. A JSON Object containing user-annotated properties as key-value pairs. |
| `guid_thing` | `TEXT` | | Foreign key to the Thing table, guid field. |
| `guid_sensor` | `TEXT` | NOT NULL | Foreign key to the Sensor table, guid field. |
| `guid_observedproperty` | `TEXT` | NOT NULL | Foreign key to the Observed Property table, guid field. |
| `guid_observingprocedure` | `TEXT` |  | Foreign key to the Observing Procedure table, guid field. |
| `guid_soilsite` | `TEXT` | CHECK | Foreign key to the Soil Site table, guid field. |
| `guid_soilprofile` | `TEXT` | CHECK | Foreign key to the Soil Profile table, guid field. |
| `guid_profileelement` | `TEXT` | CHECK | Foreign key to the Profile Element table, guid field. |
| `guid_soilderivedobject` | `TEXT` | CHECK | Foreign key to the Soil Derived Object table, guid field. |
| `guid_sample` | `TEXT` | CHECK | Foreign key to the Sample table, guid field. |

> [!NOTE]
> The columns marked `CHECK` are subject to the table-level `CHECK` constraints described in the section *Rules Applied to Fields Describing ResultType*.


### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **datastreamguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **datastreamguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.

> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Relationships (as child)
- `datastream.guid_sample` → `sample.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `sample` cascades to `datastream`.
- `datastream.guid_soilderivedobject` → `soilderivedobject.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `soilderivedobject` cascades to `datastream`.
- `datastream.guid_profileelement` → `profileelement.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `profileelement` cascades to `datastream`.
- `datastream.guid_soilprofile` → `soilprofile.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `soilprofile` cascades to `datastream`.
- `datastream.guid_soilsite` → `soilsite.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `soilsite` cascades to `datastream`.
- `datastream.guid_observingprocedure` → `observingprocedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** SET NULL)
- `datastream.guid_observedproperty` → `observedproperty.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `observedproperty` cascades to `datastream`.
- `datastream.guid_sensor` → `sensor.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `sensor` cascades to `datastream`.
- `datastream.guid_thing` → `thing.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `thing` cascades to `datastream`.
- `datastream.code_unitofmeasure` → `unitofmeasure.code` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `unitofmeasure` cascades to `datastream`.

### Referenced by (as parent)
- `observation.guid_datastream` → `datastream.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_ds_guid_observingprocedure` | No | `guid_observingprocedure` | `c` | No |
| `idx_ds_guid_soilsite` | No | `guid_soilsite` | `c` | No |
| `idx_ds_guid_soilprofile` | No | `guid_soilprofile` | `c` | No |
| `idx_ds_guid_profileelement` | No | `guid_profileelement` | `c` | No |
| `idx_ds_guid_soilderivedobject` | No | `guid_soilderivedobject` | `c` | No |
| `idx_ds_guid_sample` | No | `guid_sample` | `c` | No |
| `idx_ds_guid_thing` | No | `guid_thing` | `c` | No |
| `idx_ds_guid_sensor` | No | `guid_sensor` | `c` | No |
| `idx_ds_guid_observedproperty` | No | `guid_observedproperty` | `c` | No |
| `idx_ds_code_unitofmeasure` | No | `code_unitofmeasure` | `c` | No |
| `idx_datastream_type` | No | `type` | `c` | No |
| `sqlite_autoindex_datastream_1` | Yes | `guid` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on `guid`.

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `datastreamguid` / `datastreamguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID on insert when missing (NULL or empty); prevent changing it later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`

#### `datastream_bi_check_proc_prop_pair` / `datastream_bu_check_proc_prop_pair`
**When they run:** BEFORE INSERT / BEFORE UPDATE OF `guid_observingprocedure`, `guid_observedproperty`

**What they do:** If an observing procedure is supplied, verify that the **pair** (`guid_observingprocedure`, `guid_observedproperty`) is **registered** in `obsprocedure_obsdproperty`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Insert denied: the (guid_observingprocedure, guid_observedproperty) pair is not registered in obsprocedure_obsdproperty.` (on insert) or `Update denied: the (guid_observingprocedure, guid_observedproperty) pair is not registered in obsprocedure_obsdproperty.` (on update).

#### `i_codespace` / `u_codespace`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** If `codespace` is provided, ensure it exists in `codelist.id` for `collection = 'Category'`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Table datastream: Invalid value for codespace. Must be present in id of Category codelist.`

#### `datastream_bu_bounds_validate_observations`
**When it runs:** BEFORE UPDATE OF `value_min`, `value_max`

**What it does:** For `type IN ('Quantity','Count')`, scan existing `observation` rows linked to this datastream. If tightening bounds would **exclude** any existing numeric result (`result_real`), block the update.

**If the check passes:** Update proceeds.

**If the check fails:** Aborts with: `Bounds update rejected: some existing observations have result_real below the new value_min.` or `Bounds update rejected: some existing observations have result_real above the new value_max.`

#### Observation-type enforcement (`observation_bi_type_constraints` / `observation_bu_type_constraints`)
**When they run:** BEFORE INSERT / BEFORE UPDATE OF `result_text`, `result_real`, `result_boolean`, `guid_datastream` on `observation`

**What they do:** Read the linked datastream (`guid_datastream`) and enforce the **shape** of result fields and bounds:
- **Quantity**: `result_real` **NOT NULL**; `result_text` and `result_boolean` **NULL**; apply bounds when present.
- **Category**: `result_text` **NOT NULL**; others **NULL**; `result_text` must exist in codelist collection equal to datastream `codespace`.
- **Boolean**: `result_boolean` **NOT NULL** and in `(0, 1)`; others **NULL**.
- **Count**: `result_real` **NOT NULL** and **integral in value**; others **NULL**; bounds enforced like Quantity.
- **Text**: `result_text` **NOT NULL**; others **NULL**.

**If the check passes:** Insert/update proceeds.

**If the check fails:** The corresponding type-specific message is raised and the statement aborts.
