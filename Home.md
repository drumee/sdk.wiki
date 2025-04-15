# Drumee Service Routing Rules
- Unlike other Web Applications there is no hard-coded routes in the back-end code
- There is a single endpoint path to reach all the services exported by the server, i.e /-/svc/
- Each service is reachable through its unique name, which is *module*.*method*
- Drumee services are **restful** and are reachable through the syntax: protocol://hostname/-/svc/*module*.*method* or the frontend SDK methods.
- A permission requirement must be defined for each service, e.g read, write, admin...
- A service request will be only executed if the frontend privilege matches the permission requirements. 
- Drumee Service Runner is a pure Data-driven server, totally dedicated to data processing. All User Interactions are delegated to the client-side application. [Checkout this link](https://github.com/drumee#the-frontend) 
Therefore, by design, it is not possible to carry User Interaction code in the server-side code.

![Data Exchange Priciples](https://github.com/drumee/.github/blob/main/profile/images/data-exchange.png)

[See ACL example](https://github.com/drumee/sdk/wiki/ACL-example)

## What is a Drumee Service?
There are 2 ways to run a Drumee Service.
- Using restful APIs, i.e protocol://endpoint.host/-/svc/*module*.*method*
- Using Drumee SDK functions, directly callable from the UI toolkit, see example below.


In both cases, the general principles are the same:
- GET arguments may be a URL-encoded JSON object or a string of URL-encoded key-value pairs
- POST/DELETE/PUT arguments are JSON OBJECT or ARRAY embodied in the request body

### Examples 
- Send a GET request using Drumee SDK API
```console
this.fetchService("mymodule.mymethod", {myfield:myvalue, ...mydata}).then((response_data)=>{...}).catch(()=>{})
```
- Send a GET request using curl 
```console
curl -X GET https://endpoint.host/-/svc/mymodule.mymethod?myfield=myvalue&...
```
- Send a POST/DELETE/PUT request using Drumee SDK API
```console
this.postService("mymodule.mymethod", {myfield:myvalue, ...mydata}).then((response_data)=>{...}).catch(()=>{})
```
- Send a POST request using curl
```console
curl -X POST https://endpoint.host/-/svc/mymodule.mymethod \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
     -d '{
           "myfield": "myvalue", ...
         }'
```

Beside its name, the service shall be executed within a specific context:
- **session** defines the privileges granted to the incoming request
- **acl** implements fine grain security check [see ACL principle](https://github.com/drumee/sdk/wiki/Access-Control-List)
- **input** parses and analyses data sent by the frontend, provide input data to the SDK during the session being
- **output** format data returned by the service, send it as restful response.
- **exception** send error message if the service execution has failed or was denied 

## What is a Drumee Module?
A Drumee Module may be a CommonJS or EcmaScript module, extended from a [Drumee Core module](https://github.com/drumee/server-core/wiki). 

