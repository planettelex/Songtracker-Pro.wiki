# API Documentation
## System Operations
| Verb | Path | Operation |
| ---- | ---- | --------- |
| GET | / | Get API info |
| POST | /login | Login user |
| POST | /logout | Logout user |
| GET | /system | Get system info |
| POST | /system/seed | Seed system data |
| GET | /countries | List countries |
| GET | /performing-rights-organizations | List performing rights organizations |
| GET | /services | List services |
| GET | /platforms | List platforms |
| POST | /platforms | Add platform |
| GET | /platforms/{id} | Get platform |
| PUT | /platforms/{id} | Update platform |
## User Operations
| Verb | Path | Operation |
| ---- | ---- | --------- |
| GET | /invitations | List invitations |
| POST | /invitations | Send invitation |
| GET | /invitations/{uuid} | Get invitation |
| POST | /invitations/{uuid} | Accept invitation |
| PUT | /invitations/{uuid} | Resend invitation |
| DELETE | /invitations/{uuid} | Delete invitation |
| GET | /users | List users |
| POST | /users | Add user |
| GET | /users/{id} | Get user|
| PUT | /users/{id} | Update user |
| GET | /users/{id}/accounts | List user accounts |
| POST | /users/{id}/accounts | Add user account |
| PUT | /users/{id}/accounts/{id} | Update user account |
| DELETE | /users/{id}/accounts/{id} | Delete user account |
## Publisher Operations
| Verb | Path | Operation |
| ---- | ---- | --------- |
| GET | /publishers | List publishers |
| POST | /publishers | Add publishers |
| GET | /publishers/{id} | Get publisher |
| PUT | /publishers/{id} | Update publisher |
## Record Label Operations
| Verb | Path | Operation |
| ---- | ---- | --------- |
| GET | /record-labels | List record labels |
| POST | /record-labels | Add record label |
| GET | /record-labels/{id} | Get record label |
| PUT | /record-labels/{id} | Update record label |
## Artist Operations
| Verb | Path | Operation |
| ---- | ---- | --------- |
| GET | /artists | List artists |
| POST | /artists | Add artist |
| GET | /artists/{id} | Get artist |
| PUT | /artists/{id} | Update artist |
| GET | /artists/{id}/accounts | List artist accounts |
| POST | /artists/{id}/accounts | Add artist account |
| PUT | /artists/{id}/accounts/{id} | Update artist account |
| DELETE | /artists/{id}/accounts/{id} | Delete artist account |
| GET | /artists/{id}/links | List artist links |
| POST | /artists/{id}/links | Add artist link |
| DELETE | /artists/{id}/links/{id} | Delete artist link |
| GET | /artists/{id}/managers | List artist managers |
| POST | /artists/{id}/managers | Add artist manager |
| DELETE | /artists/{id}/managers/{id} | Delete artist manager |
| GET | /artists/{id}/members | List artist members |
| POST | /artists/{id}/members | Add artist member |
| DELETE | /artists/{id}/members/{id} | Delete artist member |