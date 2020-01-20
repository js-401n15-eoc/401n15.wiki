## NoSQL
- storing all the information in one document (think one ginormous JSON)
- optimal for read operations (O(1) lookup) and slow for write (have to convert to obj to edit properties and then re-write)

## ORM (object relation mapping)
- Mongoose and ORM for Mongo DB will save the day!

### The magic of Mongoose
- Schema: the rules to structure your data
- CRUD methods for working with data

Schema example:
```
const players = mongoose.Schema({
  name: { type: String, required: true },
  position: { type: String, required: true, uppercase: true, enum: ['P', 'C', '1B', '2B', '3B', 'SS', 'LF', 'RF', 'CF'] },
  throws: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  bats: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  team: { type: String, required: true },
});
```

CRUD methods:
```
    let newRecord = new schema(record);
    return newRecord.save();

    schema.findOneByIdAndDelete(id);

    schema(findById(id));
```

Mongoose setup: https://mongoosejs.com/docs/index.html

To run a local mongodb server: `mongod --dbpath=[/PATH/TO/DATA/FOLDER]`
- Replace `/PATH/TO/DATA/FOLDER` with whatever location you want mongo to store data
- command line client: mongo


### Alternatives to Mongo
- MLab: https://www.mlab.com/
- Atlas: https://www.mongodb.com/cloud/atlas
- DynamoDB: https://aws.amazon.com/dynamodb/
- CosmoDB: https://cosmos.azure.com/

## Articles/Docs
- https://www.thegeekstuff.com/2014/01/sql-vs-nosql-db/?utm_source=tuicool
- https://highlyscalable.wordpress.com/2012/03/01/nosql-data-modeling-techniques/
- https://mongoosejs.com/docs/api.html#Model
- https://mongoosejs.com/docs/middleware.html
- https://www.npmjs.com/package/mongodb-memory-server
- https://github.com/visionmedia/supertest
