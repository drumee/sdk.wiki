## Example https://drumee.io/-/svc/yp.hello
This request will use the module yellow page defined in [service/yp.js](https://github.com/drumee/services-router/blob/main/service/yp.js)

The method that will be invoked is [hello](https://github.com/drumee/services-router/blob/main/service/yp.js#L246)

Before running the service, Drumee Router shall check whether the request can be granted. To do this, it will look into the [acl definition](https://github.com/drumee/services-router/blob/main/acl/yp.json#L101C6-L101C11). 

- Undefined definition shall trigger permission denied.
- Once the definition found, the router shall check the privilege attached to the request against [permission required to run the service](https://github.com/drumee/services-router/blob/main/acl/yp.json#L101C6-L101C11). This one is granted to anyone (anonymous), therefore it shall be granted automatically. Others may required higher privilege, such as admin, owner, write, etc.
- Unsatisfied privilege check shall be rejected as permission denied (403)

Other request may require more complexe definition. For instance, [moving a file](https://github.com/drumee/services-router/blob/main/acl/media.json#L242C6-L242C10), this request must have the privilege to read from the source and the write privilege on the destination.
