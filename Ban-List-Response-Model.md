> [Return to home](Home)  
>  
> [Return to models](Models)

## BannedUser

| Parameter | Type |
| --- | --- |
| `reason` | string |
| `banned_by` | string |
| `expires` | integer |
| `is_revoked` | boolean |
| `revoked_by` | string |
| `revoke_reason` | string |

## Ban List Response Model

| Parameter | Type |
| --- | --- |
| `data` | [[BannedUser](#BannedUser)] |