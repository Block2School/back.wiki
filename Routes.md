> [Return to home](Home)

## Routes list  

| Endpoint | Request | Authentication |
| --- | --- | --- |
| [`/login`](Login-Route) | POST | |
| [`/user/profile`](User-Profile-Route) | GET, PATCH | JWT |
| [`/tuto/all`](Tuto-All-Route) | GET | |
| [`/tuto/<id>`](Tuto-ID-Route) | GET | |
| [`/tuto/category/all`](Tuto-Get-All-Categories-Route) | GET | |
| [`/tuto/category/<category>`](Tuto-Get-By-Category-Route) | GET | |
| [`/tuto/scoreboard/<id>`](Tuto-Get-Scoreboard-ID-Route) | GET | |
| [`/tuto/success/<id>`](Tuto-Get-Success-ID-Route) | GET | |
| [`/tuto/scoreboard/me`](Tuto-Get-User-Scoreboard-Route) | GET | JWT |
| [`/tuto/scoreboard/me/<id>`](Tuto-Get-User-Scoreboard-ID-Route) | GET | JWT |
| [`/tuto/success/me`](Tuto-Get-User-Success-Route) | GET | JWT |
| [`/tuto/complete`](Tuto-Complete-Route) | POST | JWT |
| [`/admin/banlist/<uuid>`](Get-User-Total-Bans-Route) | GET | Mod JWT |
| [`/admin/ban`](Ban-Route) | POST | Mod JWT |
| [`/admin/unban`](Unban-Route) | POST | Mod JWT |
| [`/admin/mod`](Admin-Set-Mod-Route) | POST | Admin JWT |
| [`/admin/tuto/create`](Tutorial-Creation-Route) | POST | Admin JWT |
| [`/admin/tuto/update`](Tutorial-Edit-Route) | PATCH | Admin JWT |
| [`/admin/tuto/toggle`](Tutorial-Toggle-Route) | PATCH | Admin JWT |
| [`/admin/category/create`](Category-Create-Route) | POST | Admin JWT |
| [`/admin/category/update`](Category-Update-Route) | PATCH | Admin JWT |
| [`/admin/category/delete`](Category-Delete-Route) | DELETE | Admin JWT |