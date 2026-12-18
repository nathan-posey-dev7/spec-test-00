## Table 1

A table that shows some values.

| Name | Data Type | Allow Nulls | Default |
| :-- | --- | --- | --: |
| Id | INT IDENTITY(1, 1) | No | |
| Name | NVARCHAR(450) | No | |
| Description | NVARCHAR(3000) | No | |
| ... | ... | ... | |
| CreatedByUserId | INT | No | |
| CreatedDate | DATETIME2 | No | |

### Notes
 - Check for datetime default date
 - Make sure IsDeleted has integrity
 - Name default constraints
 - Add indexes for foreign keys
 - Name the primary keys
