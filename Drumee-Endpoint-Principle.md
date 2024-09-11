# General principle
The server provide resources. The user uses resources. The user needs to run services to get resources. The server accepts to run service only if the user privilege is matches the permission required to execute the requested service.
## Resource
Any kind of content hosted on the server, e.g files, databases, computation, etc. Each resource belongs to a virtual host (hub) identified by a unique id. Each resource is identified by its unique id inside the hub it belongs to. Each resource is protected by its access rules, i.e permission granted to a specific user or group of users. 
## User
The user is the originator of the request sent to the server. This may be a humain or a machine. A user may be identified by his credentials or access token. Each identified user is attached to a unique user id. Any unidentified user is attached to a special user id, call nobody. A request is always attached to a user, identified or not. 