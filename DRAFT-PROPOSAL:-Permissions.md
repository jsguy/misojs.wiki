# DRAFT PROPOSAL: Permissions

The permissions in miso are set in the permissions.json file located in the `cfg/` folder. You can add arbitrary roles for permissions, which makes the system relatively simple and flexible.


## permissions.json

The structure of each entry in the permissions object looks like so:

* **key**: dot-separated paths for controller.action entities
* **value**: a string or an object with allow/deny entries


### Controller.action example

```javascript
"user.edit": {
	"deny": "*",
	"allow": ["admin", "support"]
}
```

This means that for the `user` controller, we deny access to the `edit` action for everyone except users that have the "admin" and/or "support" roles.
The "*" means "all", you can either use a star or have a list of user types as the value.


### API example

```javascript
"api.user.find": {
	"deny": "*",
	"allow": ["admin"]
}
```

This means that for the `user` API, we deny access to the `find` method for everyone except users that have the "admin" and/or "support" roles.


## Deny

Deny will dis-allow access to an entity, but cannot override an `allow` that has been assigned to the same entity


## Allow

Allow will grant access to an entity, and will override any `deny` that has been assigned to the same entity


## Usage

In order to get access to a permission restricted endpoint, you'll need to create a user that includes a role or set of roles, of which the name of at least one matches the role in the permissions name exactly.
This means either using the sample implementation in `/system/api/authentication`, or implementing your own login method where the server-side session has userRoles set.

## How is it implemented

***Note: This is a DRAFT proposal of how it might work***

When the user is logged in, a user object is added to the session, and the misoGlobal object, with the associated roles.
On the server side, the session also contains a secret value that can be used to check that it has been properly authenticated.
When an endpoint is accessed


### APIs

#### Server

The file `system/api/api_endpoint.js` is used by all APIs - it checks the user is authenticated, and has the correct permissions - it will return an error object with:

```javascript
{"access": "denied"}
```

If either the user is not authenticated, or does not have enough permissions.

#### Client



### MVCs

#### Server

The file `system/index.js` will check for authentication and permissions, 

#### Client

The file `system/main.view.js` will generate a method that knows what permissions each action requires, and compare to the user
