> [Return to home](Home)

**Table name** : `account_tutorial_completion`

## Model  

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| uuid | character varying | :white_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | |
| tutorial_id | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| total_completions | integer | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `1` | |
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

## See also  
[Databases](Databases) wiki page