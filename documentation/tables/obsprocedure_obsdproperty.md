# Observed Procedure - Observed Property

## Definition

> *The **`obsprocedure_obsdproperty`** table defines a **many‑to‑many relationship** between observing procedures and observed properties, linking the **`observingprocedure`** and **`observedproperty`** tables. This relationship allows a single observing procedure to be associated with one or more observed properties and, conversely, enables the same observed property to be used by multiple observing procedures.*


## Integrity rule used by `datastream`

Only **procedure–property pairs** that are explicitly registered in **`obsprocedure_obsdproperty`** **shall** be persisted in the **`datastream`** table (`guid_observingprocedure`, `guid_observedproperty`).  
This constraint **shall be enforced** by triggers that verify pair membership **prior to** INSERT and UPDATE operations on `datastream`.  

>[!WARNING]
>If the specified pair **is not present** in `obsprocedure_obsdproperty`, the operation **shall be rejected** and the record **shall not be saved**.  
>Accordingly, each `datastream` **shall declare only** Observed Procedure - Observed Property combinations that are pre‑defined in the relational catalogue.



<p>&nbsp;</p>

<p>
  <img src="../assets/obsprocedure_obsdproperty.svg"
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

## Table: `obsprocedure_obsdproperty`

### Columns

| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| `id` | `INTEGER` | PRIMARY KEY | A unique, read-only attribute that serves as an identifier for the entity. |
| `guid_observingprocedure` | `TEXT` | NOT NULL, CHECK | Foreign key to the Observing Procedure table, guid field. |
| `guid_observedproperty` | `TEXT` | NOT NULL, CHECK | Foreign key to the Observed Property table, guid field. |

> [!NOTE]
> The pair (`guid_observingprocedure`, `guid_observedproperty`) is `UNIQUE`: the same procedure–property pair cannot be registered twice.  
> `CHECK` constraints on **`guid_observingprocedure`** and **`guid_observedproperty`**: when not NULL, it must be a well-formed URI, that is: a text without leading/trailing spaces and without any whitespace character (space, TAB, LF, CR), starting with the scheme `http://`, `https://` or `ftp://` (case-insensitive), followed by a non-empty authority (host) that does not end with a dot.

### Relationships (as child)
- `obsprocedure_obsdproperty.guid_observedproperty` → `observedproperty.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `observedproperty` cascades to `obsprocedure_obsdproperty`.
- `obsprocedure_obsdproperty.guid_observingprocedure` → `observingprocedure.guid` (**ON UPDATE** CASCADE, **ON DELETE** CASCADE)
  - *Note:* delete on `observingprocedure` cascades to `obsprocedure_obsdproperty`.

### Referenced by (as parent)
- None

### Indexes

| Name | Unique | Columns | Origin | Partial |
|------|--------|---------|--------|---------|
| `idx_obsproc_obsprop_observedproperty` | No | `guid_observedproperty` | `c` | No |
| `sqlite_autoindex_obsprocedure_obsdproperty_1` | Yes | `guid_observingprocedure`, `guid_observedproperty` | `u` | No |

*Note:* the `sqlite_autoindex_…` index (origin `u`) is created automatically by SQLite to enforce the `UNIQUE` constraint declared on (`guid_observingprocedure`, `guid_observedproperty`).

### Triggers
- None

