> [Return to home](Home)

**Table name** : `user_tutorial_score`

## Model  

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| uuid | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| tutorial_id | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| language | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| characters | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| lines | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

Unique constraint with `uuid`, `tutorial_id` and `language`

## See also  
[Databases](Databases) wiki page