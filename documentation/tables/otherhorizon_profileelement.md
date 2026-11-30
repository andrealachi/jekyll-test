# Other Horizon - Profile Element

## Definition

> *The **`otherhorizon_profileelement`** table defines a many-to-many relationship between soil profile elements and alternative horizon notations, linking the **`profileelement`** and **`otherhorizonnotationtype`** tables. This relationship allows a single profile element (horizon) to be associated with one or more additional horizon notation types and, conversely, enables the same horizon notation to be applied to multiple profile elements.*

> [!NOTE]
> Before assigning alternative horizon notations to a soil profile element, the relevant **`otherhorizonnotationtype`** entries must be defined.

<p>&nbsp;</p>

<p>
  <img src="../assets/otherhorizon_profileelement.svg"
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

## Table: `otherhorizon_profileelement`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | Primary Key of the Table. |
| `guid_profileelement` | `TEXT` | NOT NULL | Foreign key to the ProfileElement table, guid field. |
| `guid_otherhorizonnotationtype` | `TEXT` | NOT NULL | Foreign key to the OtherhorizonNotationType table, guid field. |

> [!NOTE]
> The pair (`guid_profileelement`, `guid_otherhorizonnotationtype`) is `UNIQUE` (constraint `unicrelationprooth`): the same horizon notation cannot be linked twice to the same profile element.

### Relationships (as child)
- `otherhorizon_profileelement.guid_otherhorizonnotationtype` → `otherhorizonnotationtype.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `otherhorizonnotationtype` cascades to `otherhorizon_profileelement`.
- `otherhorizon_profileelement.guid_profileelement` → `profileelement.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `profileelement` cascades to `otherhorizon_profileelement`.

### Referenced by (as parent)
- None

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_otherhorizon_profileelement_notation` | No | `guid_otherhorizonnotationtype` | `c` | No |
| `sqlite_autoindex_otherhorizon_profileelement_1` | Yes | `guid_profileelement`, `guid_otherhorizonnotationtype` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on (`guid_profileelement`, `guid_otherhorizonnotationtype`).

### Triggers
For every trigger you will find:

- **When it runs** (BEFORE/AFTER, INSERT/UPDATE/DELETE)
- **What it reads and compares** (columns, lookups in other tables)
- **What happens on success** (the statement proceeds, optional updates)
- **What happens on failure** (the exact error text raised)

 


#### `i_ceckothprofileelementtype` / `u_ceckothprofileelementtype`
**When they run:** BEFORE INSERT / BEFORE UPDATE

**What they do:** Read `profileelementtype` of the linked `profileelement` (`guid_profileelement`) and reject the row when it is **LAYER** (`profileelementtype = 1`), so that only **HORIZON** (`profileelementtype = 0`) profile elements are accepted. If no matching profile element is found, the check is not applied.

**If the check passes:** Statement proceeds.

**If the check fails:** Aborts with: `Table otherhorizon_profileelement: The associated profileelement must have profileelementtype = 0 (HORIZON)`.


