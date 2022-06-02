> [Return to home](Home)

## Définition  

**Un token JWT est créé lors de la requête à l'endpoint [`/login`](Login-Route)**  

| Key | Type | Comments |
| --- | --- | --- |
| `uuid` | string | User UUID |
| `expires` | timestamp | Expiration date |

The JWT expires **_2 hours_** after his creation.

## JWT

The JWT is decrypted and check if it's expired or not.

## Mod JWT

The Mod JWT is like the JWT but it will also check inside the [Account Moderation Table](AccountModeration-Table) if the user has moderation type `1`.

## Admin JWT

The Admin JWT is like the JWT but it will also check inside the [Account Moderation Table](AccountModeration-Table) if the user has moderation type `2`.