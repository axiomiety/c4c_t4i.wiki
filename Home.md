Welcome to the c4c_t4i wiki!

### Generating schemas

Even though MongoDB is schemaless, it often pays to have schemas - and `mongoose` requires them. It'd be great to generate those automatically from the sample JSON objects we obtained. ~~I tried a couple of `node` modules (like `json-schema-by-example`) but couldn't get nested arrays to be properly 'schema-tised'. Instead I used the tool on [jsonschema](http://jsonschema.net/) to generate the schemas.~~ Bummer - it looks like those tools work! It's just that when printing the schema, nested structures aren't displayed. Example below:

    > var data = fs.readFileSync('utils/dbschema/question_set.json', 'utf8');
    > var o = JSON.parse(data)
    > var generator = require('generate-schema');
    > var s = generator.json(o)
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

    > var mongoose = require('mongoose')
    > mongoose.connect('mongodb://localhost/t4i')
    > var json_schema = require('json-schema-converter')
    > var mongoose_schema = json_schema.to_mongoose_schema(s)
    > var Schema = mongoose.Schema(mongoose_schema)
    > var model =  mongoose.model('QuestionSet', Schema )
    > m.find(function(err, qs) {console.log(qs)})
    > [ { _id: 57d4f55ac07b5b4c13318610,
        question_set_id: 'city_2016_my_math',
        author: 'tni@teachforindia.org',
        description: 'question set description goes here',
        city: 'mumbai',
        year: 2016,
        type: 'questions set type',
        subject: 'question set subject',
        level: 1,
        grade: 1,
        questionList: [ 3 ],
        questions: { '3': [Object] } } ]

*WARNING*: the schema above doesn't deal with `questions` properly - it should be of the `additionalProperties` type, and `questionList` should ideally be a list of strings (keys in JSON can only be strings technically). I had to edit it manually.
