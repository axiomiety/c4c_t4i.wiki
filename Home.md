Welcome to the c4c_t4i wiki!

### Generating schemas

Even though MongoDB is schemaless, it often pays to have schemas - and `mongoose` requires them. It'd be great to generate those automatically from the sample JSON objects we obtained. ~~I tried a couple of `node` modules (like `json-schema-by-example`) but couldn't get nested arrays to be properly 'schema-tised'. Instead I used the tool on [jsonschema](http://jsonschema.net/) to generate the schemas.~~ Bummer - it looks like those tools work! It's just that when printing the schema, nested structures aren't displayed. Example below:

    > var data = fs.readFileSync('utils/dbschema/question_set.json', 'utf8');
    undefined
    > var o = JSON.parse(data)
    undefined
    > var generator = require('generate-schema');
    undefined
    > var s = generator.json(o)
    undefinedo
    > s
    { '$schema': 'http://json-schema.org/draft-04/schema#',
      type: 'object',
      properties:
       { question_set_id: { type: 'string' },
         author: { type: 'string' },
         description: { type: 'string' },
         city: { type: 'string' },
         year: { type: 'number' },
         type: { type: 'string' },
         subject: { type: 'string' },
         level: { type: 'number' },
         grade: { type: 'number' },
         questions: { type: 'object', properties: [Object] },
         questionList: { type: 'array', items: [Object] } } }
    > s.properties.questionList
    { type: 'array', items: { type: 'number' } }

Note however that the `generate-schema` module should be able to handle `mongoose` schemas - but trying this on the above leads to some funky types (note the 'Date' type for questions):

    > var ss = generator.mongoose(o)
    undefined
    > ss
    { question_set_id: 'String',
      author: 'String',
      description: 'String',
      city: 'String',
      year: 'Date',
      type: 'Date',
      subject: 'Date',
      level: 'Date',
      grade: 'Date',
      questions: 'Date',
      questionList: 'Date' }

And to write the schema to file use `> fs.writeFileSync('utils/dbschema/question_set.json',JSON.stringify(s))`.