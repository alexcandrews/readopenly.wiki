## Database Schema:
Our database schema is fairly simple. We save data for our users so they can login and out and be able to have their library persist. This includes a name, username, and password (as well as the hashed & salted password). Additionally we have a fairly simple structure for our library items. It includes the title of the book, paper, resource, etc. We chose "location" (meaning the url/link) to be the unique identifier for a library item. The description, authors, tags (ie for implementing a smarter search later on) would also be very helpful information. Each library item is also linked to a list of users. We hoped to map it the other way (ie the user has a list of books), but had trouble implementing it and had to stick with it this way.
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