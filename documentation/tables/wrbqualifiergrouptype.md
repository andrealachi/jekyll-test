# WRB Qualifier Group Type

> “*A data type to define the group of a qualifier and its possible specifier(s), its place and
position with regard to the World Reference Base (WRB)*”[^1]
> [^1]: European Commission – Joint Research Centre (JRC),  
**INSPIRE Data Specification on Soil – Technical Guidelines**,  
D2.8.III.3.  
https://inspire-mif.github.io/technical-guidelines/data/so/dataspecification_so.pdf




<p>&nbsp;</p>

<p>
  <img src="../assets/wrbqualifiergrouptype.svg"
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

## Table: `wrbqualifiergrouptype`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | Primary Key of the Table. |
| `guid` | `TEXT` | UNIQUE | Universally unique identifier. |
| `wrbversion` | `TEXT` | NOT NULL, DEFAULT 'https://inspire.ec.europa.eu/codelist/WRBReferenceSoilGroupValue' | Indicates the WRB classification version. |
| `qualifierplace` | `TEXT` | NOT NULL | Attribute to indicate the placement of the Qualifier with regard to the WRB reference soil group (RSG). The placement can be in front of the RSG i.e. prefix or it can be behind the RSG i.e. suffix. |
| `wrbqualifier` | `TEXT` | NOT NULL | Name element of WRB, 2nd level of classification. |
| `wrbspecifier_1` | `TEXT` | CHECK | First code that indicates the degree of expression of a qualifier or the depth range of which the qualifier applies. |
| `wrbspecifier_2` | `TEXT` | CHECK | Second code that indicates the degree of expression of a qualifier or the depth range of which the qualifier applies. |

> [!NOTE]
> The combination (`wrbversion`, `qualifierplace`, `wrbqualifier`, `wrbspecifier_1`, `wrbspecifier_2`) is `UNIQUE`.  
> `CHECK` constraints on the specifiers: `wrbspecifier_2` can be provided only if `wrbspecifier_1` is provided; if both are provided, `wrbspecifier_1` and `wrbspecifier_2` must be different.


### Table Identifiers
In this table, the primary key is the *id* field (integer, auto-incrementing).  
There is also a text field named **GUID**, which stores a *UUID* (Universally Unique Identifier) compliant with RFC 4122.

Although GUID is not mandatory at the schema level (it is not declared NOT NULL), it is declared `UNIQUE` and its functional requirement is enforced by two triggers:
- **wrbqualifiergrouptypeguid (INSERT)** trigger: if GUID is missing or empty, a correctly formatted UUID is generated and inserted automatically.
- **wrbqualifiergrouptypeguidupdate (UPDATE)** trigger: prevents any modification of GUID after insertion, making it immutable (effectively behaving as a stable key).  

Any foreign keys (FK) from other tables reference this table’s GUID field rather than the id field, ensuring stable and interoperable references across datasets and database instances.
> [!NOTE]
> **GUID management** is handled by database triggers, which ensure their automatic generation at the time of record insertion, **without any user involvement**.

### Coded Fields

The **`wrbversion`**, **`qualifierplace`**, **`wrbqualifier`**, **`wrbspecifier_1`** and **`wrbspecifier_2`** fields are **coded fields**(*codelist-based attribute*), meaning that they can only contain values belonging to a predefined **codelists**, in accordance with the INSPIRE specifications. `wrbversion` is an internal codelist used to select the year of the WRB classification (see the [documentation](codelist.md)).


> [!WARNING]
> Any attempt to insert a value that is not included in the corresponding codelist is considered **invalid** by the system and will result in the **failure of the data insertion operation**.

#### Codelist Definition

The complete list of allowed codes is stored in the **codelist table**.  
The associated [documentation](codelist.md), provides a detailed description of:

- which codes are available (INSPIRE codelist URL),
- the database tables to which each codelist applies,
- the fields for which each code is valid,

in accordance with the adopted conceptual model.

#### Validation and Data Entry

The semantic and syntactic validation of the inserted values is enforced at the database level through dedicated **control triggers** 
(i_qualifierplace/u_qualifierplace/i_wrbqualifier/u_wrbqualifier/i_wrbspecifier_1/u_wrbspecifier_1/i_wrbspecifier_2/u_wrbspecifier_2/i_wrbqualversion/u_wrbqualversion), ensuring compliance with the defined codelists.

> [!IMPORTANT]
>During data entry via the **QGIS interface**, users are supported by **dropdown menus** that display only the valid codes for the selected field.

> [!NOTE]
>This mechanism **reduces the risk of data entry errors** and guarantees alignment with the constraints imposed by the INSPIRE codelists.

### Relationships (as child)
- None

### Referenced by (as parent)
- `wrbqualifiergroup_profile.guid_wrbqualifiergrouptype` → `wrbqualifiergrouptype.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `sqlite_autoindex_wrbqualifiergrouptype_1` | Yes | `guid` | `u` | No |
| `sqlite_autoindex_wrbqualifiergrouptype_2` | Yes | `wrbversion`, `qualifierplace`, `wrbqualifier`, `wrbspecifier_1`, `wrbspecifier_2` | `u` | No |

*Note:* the `sqlite_autoindex_…` indexes (origin `u`) are created automatically by SQLite to enforce the `UNIQUE` constraints declared on `guid` and on (`wrbversion`, `qualifierplace`, `wrbqualifier`, `wrbspecifier_1`, `wrbspecifier_2`).

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `wrbqualifiergrouptypeguid` / `wrbqualifiergrouptypeguidupdate`
**When they run:** AFTER INSERT / BEFORE UPDATE OF `guid`

**What they do:** Assign GUID when missing (NULL or empty); prevent changing it later once it has been set.

**If the check passes:** Insert writes GUID; unchanged updates proceed.

**If the check fails:** On change, abort with: `Cannot update guid column.`

#### `i_wrbqualifier` / `u_wrbqualifier`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Based on `wrbversion`, pick the appropriate **year’s codelist** (current/2014/2022) and verify `wrbqualifier` exists there.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with (verbatim): `Table wrbqualifiergrouptype: Invalid value for wrbversion. Must be present in id of the correct year codelist collection.`

#### `i_qualifierplace` / `u_qualifierplace`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Ensure `qualifierplace` exists in **WRBQualifierPlaceValue**.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Table wrbqualifiergrouptype: Invalid value for qualifierplace. Must be present in id of wrbqualifierplacevalue codelist.`

#### `i_wrbspecifier_1/2` / `u_wrbspecifier_1/2`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** When provided, `wrbspecifier_1` and `wrbspecifier_2` must exist in the **WRBSpecifierValue** collection corresponding to `wrbversion`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with (verbatim): `Table wrbqualifiergrouptype: Invalid value for wrbversion. Must be present in id of the correct year codelist collection.`

#### `i_wrbqualversion` / `u_wrbqualversion`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Ensure `wrbversion` exists in `codelist.id` for `collection = 'wrbversion'`.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with (verbatim): `Table soilprofile: Invalid value for wrbversion. Must be present in id of wrbreferencesoilgroupvalue codelist.`

#### `i_unique_wrbqualifiergrouptype` / `u_unique_wrbqualifiergrouptype`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Enforce **composite uniqueness** for the tuple `(wrbversion, qualifierplace, wrbqualifier, wrbspecifier_1, wrbspecifier_2)`, treating two NULL specifiers as equal (the `UNIQUE` constraint on the same columns does not detect duplicates when a specifier is NULL).

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Duplicate entry found for wrbversion, qualifierplace, wrbqualifier, wrbspecifier_1, wrbspecifier_2.`
