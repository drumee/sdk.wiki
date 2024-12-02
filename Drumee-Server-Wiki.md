# Drumee Service Routing Rules
- Unlike other Web Applications there is no hard-coded routes in the back-end code
- There is a single endpoint path to reach all the services exported by the server i.e /-/svc/
- Each service is reachable through its unique name, which is *module*.*method*
- Drumee services are **restful** and are reachable through the syntax: protocol://hostname/-/svc/*module*.*method*?*encoded-data-set*
## What is a Drumee Service?
A Drumee service is defined by 
- **name**=*module*.*method which is made of a module name and a method name
- **acl**=Access Control List, i.e a the request must comply to the privilege condition described in the **acl file**
## What is a Drumee Module?
A Drumee Module is a set of Drumee Services

Typically, a Drumee Server Project shall contain at least two directories
- **acl** to define required privilege to run the requested service, only services defined are exported to the client client
- **service** to define all the modules and methods required to fulfill the api specs
- **schemas** (optional) as Drumee Server is dedicated to data processing, it's recommended to delegate this task to the Database Server. This directory is dedicated to put all DB related assets, such as tables definitions, stored procedures, etc.

## Example https://drumee.io/-/svc/yp.hello
This request will use the module yellow page defined in [service/yp.js](https://github.com/drumee/services-router/blob/main/service/yp.js)

The method that will be invoked is [hello](https://github.com/drumee/services-router/blob/main/service/yp.js#L246)

Before running the service, Drumee Router shall check whether the request can be granted. To do this, it will look into the [acl definition](https://github.com/drumee/services-router/blob/main/acl/yp.json#L101C6-L101C11). 

- Undefined definition shall trigger permission denied.
- Once the definition found, the router shall check the privilege attached to the request against [permission required to run the service](https://github.com/drumee/services-router/blob/main/acl/yp.json#L101C6-L101C11). This one is granted to anyone (anonymous), therefore it shall be granted automatically. Others may required higher privilege, such as admin, owner, write, etc.
- Unsatisfied privilege check shall be rejected as permission denied (403)

Other request may require more complexe definition. For instance, [moving a file](https://github.com/drumee/services-router/blob/main/acl/media.json#L242C6-L242C10), this request must have the privilege to read from the source and the write privilege on the destination.
