# Drumee Service Routing Rules
- Unlike other Web Applications there is no hard-coded routes in the back-end code
- There is a single endpoint path to reach all the services exported by the server i.e /-/svc/
- Each service is reachable through its unique name, which is *module*.*method*
- Drumee services are **restful** and are reachable through the syntax: protocol://hostname/-/svc/*module*.*method*?*encoded-data-set*
- Drumee Service Router is totally dedicated to data processing. All User Interactions are delegated to the client-side application. Therefore, by design, it is not possible to carry User Interaction code in the server-side code.

![Data Exchange Priciples](https://github.com/drumee/.github/blob/main/profile/images/data-exchange.png)

## What is a Drumee Service?
From the API point of view, a Drumee services is a **restful** request reachable through the syntax protocol://hostname/-/svc/*module*.*method*?*encoded-data-set*.

From the application point of view, a Drumee service is a method/function exported by a Drumee Module. It's defined by a unique name, based on dotted notation *module*.*method, which is made of a module name and a method name.

Beside its name, the service shall be executed within a specific context:
- **session** defines the privileges granted to the incoming request
- **acl (Access Control List)** checks the permission required to run the requested service against the session privilege
- **input** parses and analyses data provided to run the service
- **output** sends data returned by the method, if applicable
- **exception** send error message if the service execution has failed or was denied 

## What is a Drumee Module?
A Drumee Module may be a CommonJS or EcmaScript module, extended from a [Drumee Core module](https://github.com/drumee/server-core/wiki). 

