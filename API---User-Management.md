#User Management API

## GET /user
* "user_admin" scope required
* login required

Returns a list of all users.

`curl -i --user admin:<pw> -X GET http://localhost:4000/user`

```json
{
	"users": [
	{
     "active": true, 
     "email": "email@email", 
     "first_name": null, 
     "id": 1, 
     "last_name": null, 
     "organization_id": null, 
     "phone_alternate": null, 
     "phone_primary": null, 
     "role": "Administrator", 
     "scopes": [
       "user_admin"
     ], 
     "user_id": "1", 
     "user_name": "admin"
    }
  ]
}
```

##GET /user/<int:id>
* "user_admin" scope required
* login required

Returns a single user by id.

`curl -i --user admin:<pw> -X GET http://localhost:4000/user/1`

```json
{
  "active": true, 
  "email": "email@email", 
  "first_name": null, 
  "id": 1, 
  "last_name": null, 
  "organization_id": null, 
  "phone_alternate": null, 
  "phone_primary": null, 
  "role": "Administrator", 
  "scopes": [
    "user_admin"
  ], 
  "user_id": "1", 
  "user_name": "admin"
}
```

## POST /user

## PUT /user/<int:id>