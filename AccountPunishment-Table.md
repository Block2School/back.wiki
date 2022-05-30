> [Return to home](Home)

**Table name** : `account`

## Model  

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| uuid | character varying | :white_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | |
| reason | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| banned_by | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | Mod UUID |
| expires | timestamp | :white_check_mark: | :white_check_mark: | :white_check_mark: | `null` | If null : No expiration |
| is_revoked | boolean | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `false` | true if revoked |
| revoked_by | character varying | :white_check_mark: | :white_check_mark: | :white_check_mark: | `null` | Not null only if revoked |
| revoke_reason | character varying | :white_check_mark: | :white_check_mark: | :white_check_mark: | `null` | Not null only if revoked | 
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

## See also  
[Databases](Databases) wiki page