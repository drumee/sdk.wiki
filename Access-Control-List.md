# General principle
The server provide resources. The user uses resources. The user needs to run services to get resources. However no service will be executed without passing through [access control check](https://github.com/drumee/server-core/blob/main/lib/acl.js#L97). This means that the server accepts to run a service only if the user's privilege matches the permission required to execute the requested service. 
## Resource
Any kind of content hosted on the server, e.g files, databases, computation, etc. Each resource belongs to a virtual host (hub) identified by a unique id. Each resource is identified by its unique id inside the hub it belongs to. Each resource is protected by its access rules, i.e permission granted to a specific user or group of users. 
## User
The user is the originator of the request sent to the server. This may be a humain or a machine. A user may be identified by his credentials or access token. Each identified user is attached to a unique user id. Any unidentified user is attached to a special user id, call nobody. A request is always attached to a user, identified or not. 
## the ACL
Drumee ACL is a JSON file used to 
- Export a service to the client-side
- Define the permission required to run the service
- Define the scope of the requested service

[Example](https://github.com/drumee/services-router/blob/main/acl/desk.json#L41)