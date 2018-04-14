**Initializing an End Point**
---
You need to start off by initializing an end point, this must be called within a shared file.
This is where the server handles the requests from clients; it **cannot** be used to handle server requests on the client.

**Function:**

`netPoint:CreateEndPoint(reqEP, data)`

_(1st argument)_ : `STRING; Must be unique. Does not require a specific format.`

_(2nd argument)_ : `TABLE`

**Example:**
```
local exampleEP = {}

exampleEP["testRequest"] = function(ply, value)
    return (value && "Value is true" || "Value is not true") -- The value you return is what will be sent back to the client
end

netPoint:CreateEndPoint("endPoint.Name.Here", exampleEP) -- The end point name must always be unique
```

**Requesting from an End Point**
---
Once an end point is created, now you'll want to request from it.
You can only request from an end point on the client, not on the server.

**Function:**

`netPoint:FromEndPoint(reqEP, reqID, data)`

_(1st argument)_ : `STRING; The first argument when creating an end point (the EP's unique name)`

_(2nd argument)_ : `STRING; Must be unique. Does not require a specific format.`

_(3rd argument)_ : `TABLE`

**Example:**
```
local exampleReqEP = {requestData = {}, receiveData = {}}

-- Request from the end point (w/request key) and send the value with
exampleReqEP.requestData["testRequest"] = false

-- Receive the results (if not received, it won't be called)
exampleReqEP.receiveResults["testRequest"] = function(val)
    print(val) -- In this case, this should print "Value is not true"
end

netPoint:FromEndPoint("endPoint.Name.Here", "exampleReq.client.requestTest", exampleReqEP)
```