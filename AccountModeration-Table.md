> [Return to home](Home)

**Table name** : `account_moderation`

## Model  

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| uuid | character varying | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | |
| role | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | 1 = mod ; 2 = admin |
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

## See also  
[Databases](Databases) wiki page