# Roadmap

### First Release v0.1
The first release or minimum viable features to have this be usable are:

 - [ ] Data and Routes are described via a TypeScript file or similar looking yet simple syntax. 
 - [ ] Read Data Descriptions
   - [ ] How many properties
   - [ ] Their names
   - [ ] Their types  
 - [ ] Read List of Routes/Endpoints
   - [ ] HTTP Method
   - [ ] Data that goes to it
   - [ ] Data that comes from it
   - [ ] endpoint path
 - [ ] Create a Static HTML file from the data and endpoints displaying them
   - [ ] Say what routes exist
   - [ ] Say what data goes to that route
   - [ ] Say what data is returned from that route (assuming no errors)
     
#### Example File
After phase 1, the program should be able to read a file like the following and produce some HTML page from it
```typescript
const boxes: Data = {
    count: "u16",
    brand: "string"
};

const getBoxes: Endpoint = {
    method: "GET",
    response: boxes,
    path: "/api/v1/boxes",
    description: "Get a list of available cereal boxes from the store"
};
```

### Second Release Goals
After the bare minimum, to make this more useful and enticing, Target the following goals

 - [ ] Allow comments in the file
 - [ ] Descriptions for each property within a `data` object
 - [ ] Group endpoints/routes together
 - [ ] Does this endpoint (or group) require auth (boolean)
 - [ ] CSS on HTML file to make it pretty
 - [ ] API Level properties, things that apply to the server or all endpoints
   - [ ] Base URL
   - [ ] Auth Type
   - [ ] application/json vs some binary format over gRPC

### Phase Three
 - [ ] Read From Multiple files
 - [ ] Describe Errors

### Long-term Goals
 - [ ] Web-server to serve up the documentation
 - [ ] Data constraints, "must be greater than 0"
 - [ ] Given data structures, automatically generate example data
 - [ ] test a request from the documentation
 - [ ] produce PDF output
 - [ ] Generate Type Definitions for clients in other programming languages
 - [ ] Generate simple clients