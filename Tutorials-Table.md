> [Return to home](Home)

**Table name** : `tutorials`

## Model  

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| id | integer | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | Auto increment |
| title | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| markdown_url | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| category | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| answer | text | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | JSON |
| start_code | text | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | JSON |
| should_be_check | boolean | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| enabled | boolean | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `false` | |
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

## See also  
[Databases](Databases) wiki page