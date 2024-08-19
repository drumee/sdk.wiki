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