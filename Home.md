Welcome to the c4c_t4i wiki!

### Generating schemas

Even though MongoDB is schemaless, it often pays to have schemas - and `mongoose` requires them. It'd be great to generate those automatically from the sample JSON objects we obtained. I tried a couple of `node` modules (like `json-schema-by-example`) but couldn't get nested arrays to be properly 'schema-tised'. Instead I used the tool on [jsonschema](http://jsonschema.net/) to generate the schemas.
