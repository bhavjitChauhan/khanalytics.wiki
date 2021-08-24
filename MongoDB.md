```js
db.createCollection(<name>, {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         required: [ "program_id", "timestamp", "rank", "votes", "forks" ],
         properties: {
            program_id: {
               bsonType: "string",
               description: "must be a string and is required"
            },
            timestamp: {
               bsonType: "string",
               description: "must be a string and is required"
            },
            rank: {
               bsonType: "int",
               description: "must be an integer and is required"
            },
            votes: {
               bsonType: "int",
               description: "must be an integer and is required"
            },
            forks: {
               bsonType: "int",
               description: "must be an integer and is required"
            }
         }
      }
   }
})
```