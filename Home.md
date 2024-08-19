# Drumee Service Routing Rules
- Unlike other Web Applications there is no hard-coded routes in the back-end code
- There is a single endpoint path to reach all the services exported by the server i.e /-/svc/
- Each service is reachable through its unique name, which is *module*.*method*
- Drumee services are **restful** and are reachable through the syntax: protocol://hostname/-/svc/*module*.*method*?*encoded-data-set*
- Drumee Service Router is totally dedicated to data processing. All User Interactions are delegated to the client-side application. Therefore, by design, it is not possible to carry User Interaction code in the server-side code.

![Data Exchange Priciples](https://github.com/drumee/.github/blob/main/profile/images/data-exchange.png)
## What is a Drumee Service?
A Drumee service is defined by 
- **name**=*module*.*method which is made of a module name and a method name
- **acl**=Access Control List, i.e a the request must comply to the privilege condition described in the **acl file**
- **input**
- **output**
## What is a Drumee Module?
A Drumee Module may be a CommonJS or EcmaScript module, extended from a ![Drumee Core module](https://github.com/drumee/server-core). 