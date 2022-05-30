> [Return to home](Home)

**Table name** : `account_details`

## Model

| Name | Type | Primary Key | Index | Not null | Default value | More informations |
| --- | --- | --- | --- | --- | --- | --- |
| uuid | character varying | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | | |
| wallet_address | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| username | character varying | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | | |
| email | character varying | :white_check_mark: | :white_check_mark: | :white_check_mark: | `null` | |
| created_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | |
| updated_at | timestamp | :white_check_mark: | :white_check_mark: | :heavy_check_mark: | `now()` | Automatically updated |

## See also
[Databases](Databases) wiki page