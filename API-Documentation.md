The API provides the following operations. All operations except the root path require a client key in the request header to execute. In addition to that, each endpoint has security to only allow execution by authorized users. This is implemented by including an authorization token in the request header.

Even if an endpoint is allowed to a user, some sensitive data (like tax ids) may be redacted (set to null) before returning the request based on the user type and roles.

## Headers
| Key | Value | Purpose |
| :--- | :----- | :------- |
| ClientKey | Guid | Verifies the request is from a known client. |
| AuthenticationToken | OAuth Token | Verifies the user making the request is authenticated and authorized. |

## Operations
### System
| Verb | Path | Operation | Allowed | Body |
| :---- | :---- | :--------- | :------- | :---- |
| GET | / | Get API info | _Anybody_ | |
| POST | /login | Login user | _Anybody_ | [Login](#login) |
| POST | /logout | Logout user | _Anybody_ | |
| GET | /system | Get system info | SysAdmin | |
| POST | /system/seed | Seed system data | SysAdmin | |
| GET | /countries | List countries | _Anybody_ | |
| GET | /performing-rights-organizations | List performing rights organizations | _Anybody_ | |
| GET | /services | List services | _Anybody_ | |
| GET | /platforms | List platforms | _Anybody_ | |
| POST | /platforms | Add platform | SysAdmin | [Platform](#platform) |
| GET | /platforms/{id} | Get platform | _Anybody_ | |
| PUT | /platforms/{id} | Update platform | SysAdmin | [Platform](#platform) |
### User
| Verb | Path | Operation | Allowed | Body |
| :---- | :---- | :--------- | :------- | :------- |
| GET | /invitations | List invitations | SysAdmin, PubAdmin, LabelAdmin | |
| POST | /invitations | Send invitation | SysAdmin, PubAdmin, LabelAdmin | [Invitation](#invitation) |
| GET | /invitations/{uuid} | Get invitation | _Anybody_ | |
| POST | /invitations/{uuid} | Accept invitation | _Anybody_ | |
| PUT | /invitations/{uuid} | Resend invitation | SysAdmin, PubAdmin, LabelAdmin | [Invitation](#invitation) |
| DELETE | /invitations/{uuid} | Delete invitation | SysAdmin, PubAdmin, LabelAdmin | |
| GET | /users | List users | SysAdmin, PubAdmin, LabelAdmin | |
| POST | /users | Add user | SysAdmin | [User](#user) |
| GET | /users/{id} | Get user | SysAdmin, PubAdmin, LabelAdmin, _Self_ | |
| PUT | /users/{id} | Update user | SysAdmin, PubAdmin, LabelAdmin, _Self_ | [User](#user) |
| GET | /users/{id}/accounts | List user accounts | SysAdmin, PubAdmin, LabelAdmin, _Self_ | |
| POST | /users/{id}/accounts | Add user account | SysAdmin, PubAdmin, LabelAdmin, _Self_ | [UserAccount](#useraccount) |
| PUT | /users/{id}/accounts/{id} | Update user account | SysAdmin, PubAdmin, LabelAdmin, _Self_ | [UserAccount](#useraccount) |
| DELETE | /users/{id}/accounts/{id} | Delete user account | SysAdmin, PubAdmin, LabelAdmin, _Self_ | |
### Publisher
| Verb | Path | Operation | Allowed | Body |
| :---- | :---- | :--------- | :------- | :------- |
| GET | /publishers | List publishers | SysAdmin | |
| POST | /publishers | Add publishers | SysAdmin | [Publisher](#publisher-1) |
| GET | /publishers/{id} | Get publisher | _Anybody_ | |
| PUT | /publishers/{id} | Update publisher | SysAdmin, PubAdmin | [Publisher](#publisher-1) |
### Record Label
| Verb | Path | Operation | Allowed | Body |
| :---- | :---- | :--------- | :------- | :------- |
| GET | /record-labels | List record labels | SysAdmin | |
| POST | /record-labels | Add record label | SysAdmin | [RecordLabel](#recordlabel) |
| GET | /record-labels/{id} | Get record label | _Anybody_ | |
| PUT | /record-labels/{id} | Update record label | SysAdmin, LabelAdmin | [RecordLabel](#recordlabel) |
### Artist
| Verb | Path | Operation | Allowed | Body |
| :---- | :---- | :--------- | :------- | :------- |
| GET | /artists | List artists | _Anybody_ | |
| POST | /artists | Add artist | SysAdmin, LabelAdmin | [Artist](#artist-1) |
| GET | /artists/{id} | Get artist | _Anybody_ | |
| PUT | /artists/{id} | Update artist | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [Artist](#artist-1) |
| GET | /artists/{id}/accounts | List artist accounts | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | |
| POST | /artists/{id}/accounts | Add artist account | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistAccount](#artistaccount) |
| PUT | /artists/{id}/accounts/{id} | Update artist account | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistAccount](#artistaccount) |
| DELETE | /artists/{id}/accounts/{id} | Delete artist account | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | |
| GET | /artists/{id}/links | List artist links | _Anybody_ | |
| POST | /artists/{id}/links | Add artist link | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistLink](#artistlink) |
| PUT | /artists/{id}/links/{id} | Update artist link | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistLink](#artistlink) |
| DELETE | /artists/{id}/links/{id} | Delete artist link | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | |
| GET | /artists/{id}/managers | List artist managers | _Anybody_ | |
| POST | /artists/{id}/managers | Add artist manager | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistManager](#artistmanager) |
| PUT | /artists/{id}/managers/{id} | Update artist manager | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistManager](#artistmanager) |
| GET | /artists/{id}/members | List artist members | _Anybody_ | |
| POST | /artists/{id}/members | Add artist member | SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistMember](#artistmember) |
| PUT | /artists/{id}/members/{id} | Update artist member |  SysAdmin, LabelAdmin, _Roles(ArtistMember, ArtistManager)_ | [ArtistMember](#artistmember) |

## JSON
### Artist
```json
{
  "name": "New Artist",
  "taxId": "99-000000",
  "email": "test@artist.com",
  "address": {
    "street": "7878 Main St.",
    "city": "Miami",
    "region": "FL",
    "postalCode": "33456",
    "country": {
      "id": 1,
      "name": "United States",
      "isoCode": "USA"
    }
  },
  "hasServiceMark": false,
  "websiteUrl": "http://new-artist-website.com",
  "pressKitUrl": "http://new-artist-epk.com",
  "recordLabel": {
    "id": 1,
    "name": "Record Label",
    "email": "test@recordlabel.com"
  }
}
```
### ArtistAccount
```json
{
  "platform": {
    "id": 11,
    "name": "PayPal"
  },
  "username": "@username",
  "isPreferred": true
}
```
### ArtistLink
```json
{
  "platform": {
    "id": 8,
    "name": "Facebook"
  },
  "url": "http://facebook.com/artist"
}
```
### ArtistManager
```json
{
  "artist": {
    "id": 1,
    "name": "Artist Name"
  },
  "manager": {
    "id": 2,
    "firstName": "First",
    "lastName": "Last"
  },
  "startedOn": "2019-08-28",
  "endedOn": null
}
```
### ArtistMember
```json
{
  "artist": {
    "id": 1,
    "name": "Artist Name"
  },
  "member": {
    "id": 2,
    "firstName": "First",
    "lastName": "Last"
  },
  "startedOn": "2019-08-28",
  "endedOn": null
}
```
### Invitation
```json
{
    "invitedByUserId": 1,
    "name": "Invite Name",
    "email": "email@mydomain.net",
    "type": 4,
    "roles": 3,
    "publisher": {
        "id": 1,
        "name": "Music Publisher",
        "email": "test@publisher.com"
    },
    "recordLabel": {
        "id": 1,
        "name": "Record Label",
        "email": "test@recordlabel.com"
    },
    "artist": {
        "id": 1,
        "name": "New Artist",
        "hasServiceMark": false,
        "recordLabel": {
            "id": 1,
            "name": "Record Label",
            "email": "test@recordlabel.com"
        }
    },
    "createdUser": {
        "authenticationId": "email@mydomain.net",
        "person": {
            "firstName": "First",
            "middleName": "Middle",
            "lastName": "Last",
            "nameSuffix": null,
            "phone": "(303) 333-3333",
            "address": {
                "street": "555 S. Broadway #55",
                "city": "Denver",
                "region": "CO",
                "postalCode": "80998",
                "country": {
                    "id": 1,
                    "name": "United States",
                    "isoCode": "USA"
                }
            }
        },
        "socialSecurityNumber": "999-00-8888",
        "performingRightsOrganization": {
            "id": 2,
            "name": "ASCAP"
        },
        "performingRightsOrganizationMemberNumber": "1111111",
        "soundExchangeAccountNumber": "2222222"
    }
}
```
### Login
```json
{
  "authenticationId": "email@mydomain.net",
  "authenticationToken": "OAUTHTOKEN",
  "tokenExpiration": "2021-09-06T00:01:00.000Z"
}
```
### Platform
```json
{
  "name": "New Music Platform",
  "website": "https://new.music.com",
  "services": [{
    "id": 7,
    "name": "Digital Sales"
  },{
    "id": 3,
    "name": "Live Streaming"
  }]
}
```
### Publisher
```json
{
  "name": "Music Publisher",
  "taxId": "12-345678",
  "email": "test@publisher.com",
  "phone": "(123) 123-1234",
  "address": {
    "street": "555 Six St.",
     "city": "Brooklyn",
     "region": "NY",
     "postalCode": "88888",
     "country": {
       "id": 1,
       "name": "United States",
       "isoCode": "USA"
     }
   },
   "performingRightsOrganization": {
     "id": 2,
     "name": "ASCAP"
   },
   "performingRightsOrganizationPublisherNumber": "9999999"
}
```
### RecordLabel
```json
{
  "name": "Record Label",
  "taxId": "77-123456",
  "email": "test@recordlabel.com",
  "phone": "(333) 333-3333",
  "address": {
    "street": "999 Tahoma St.",
    "city": "Sacramento",
    "region": "CA",
    "postalCode": "90243",
    "country": {
      "id": 1,
      "name": "United States",
      "isoCode": "USA"
    }
  }
}
```
### User
```json
{
  "authenticationId": "email@mydomain.net",
  "type": 4,
  "roles": 3,
  "person": {
    "firstName": "First",
    "middleName": "Middle",
    "lastName": "Last",
    "nameSuffix": null,
    "phone": "(303) 333-3333",
    "address": {
      "street": "555 S. Broadway #55",
      "city": "Denver",
      "region": "CO",
      "postalCode": "80998",
      "country": {
        "id": 1,
        "name": "United States",
        "isoCode": "USA"
      }
    }
  },
  "socialSecurityNumber": "999-00-8888",
  "performingRightsOrganization": {
    "id": 2,
    "name": "ASCAP"
  },
  "performingRightsOrganizationMemberNumber": "1111111",
  "soundExchangeAccountNumber": "2222222",
  "publisher": {
    "id": 1,
    "name": "Music Publisher",
    "email": "test@publisher.com"
   },
   "recordLabel": {
     "id": 1,
     "name": "Record Label",
     "email": "test@recordlabel.com"
   },
}
```
### UserAccount
```json
{
  "platform": {
    "id": 11,
    "name": "PayPal"
  },
  "username": "@username",
  "isPreferred": true
}
```