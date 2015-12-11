## Database Schema:

```
userSchema = new Schema({
    name: String,
    username: {type: String, index: true, unique: true},
    usertype: String,
    password_hash: String,
``` 

```
libraryItemSchema
    title: String,
    location: { type: String, index: true, unique: true },
    description: String,
    authors: [ String ],
    category: String,
    tags: [ String ],
    submittedby: {type: ObjectId, ref: 'users'},
    users: {type: ObjectId, ref: 'users'},
    created: {type: Date, default: Date.now}

```