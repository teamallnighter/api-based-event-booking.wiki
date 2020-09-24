Install Mongoose and MongoDB

```bash
npm install --save mongodb mongoose
```

Add this to your app.js replacing the username,pw and db name.

```javascript
mongoose.connect('mongodb+srv://<username>:<password>@cluster0.oxtkc.mongodb.net/<dbname>?retryWrites=true&w=majority')
.then(() => {

})
.catch(err => {
    console.log(err);
});
app.listen(3000);
```


---
Create the schema/model 
models/event.js

```javascript
const mongoose = require('mongoose');

const Schema = mongoose.Schema;

const eventSchema = new  Schema({
    title: {
        type: String,
        required: true
    },
    description: {
        type: String,
        required: true
    },
    price: {
        type: Number,
        required: true
    },
    date: {
        type: Date,
        required: true
    }
});

module.exports = mongoose.model('Event', eventSchema);
```

---

Changes in app.js

```javascript
const express = require("express");
const bodyParser = require("body-parser");
const { graphqlHTTP } = require("express-graphql");
const { buildSchema } = require("graphql");
const mongoose = require('mongoose')

const Event = require('./models/event');

const app = express();

const events = [];

app.use(bodyParser.json());

app.use(
    "/graphql",
    graphqlHTTP({
        schema: buildSchema(`
            type Event{
                _id: ID!
                title: String!
                description: String!
                price: Float!
                date: String!
            }

            input EventInput {
                title: String!
                description: String!
                price: Float!
                date: String!
            }

            type RootQuery {
                events: [Event!]!
            }

            type RootMutation {
                createEvent(eventInput: EventInput): Event
            }

            schema {
                query: RootQuery
                mutation: RootMutation
            }
        `),
        rootValue: {
            events: () => {
                return Event.find()
                .then(events => {
                    return events.map(event => {
                        return { ...event._doc };
                    })
                })
                .catch(err => {
                    throw err;
                });
            },
            createEvent: (args) => {
                const event = new Event({
                    title: args.eventInput.title,
                    description: args.eventInput.description,
                    price: +args.eventInput.price,
                    date: new Date(args.eventInput.date)
                });
                return event
                .save()
                .then(result => {
                    console.log(result);
                    return {...result._doc};
                })
                .catch(err => {
                    console.log(err);
                    throw err;
                });
                return event;
            },
        },
        graphiql: true,
    }),
);

mongoose.connect('mongodb+srv://web-site:2nq0k7fYb9vVxL7v@cluster0.oxtkc.mongodb.net/events?retryWrites=true&w=majority')
.then(() => {

})
.catch(err => {
    console.log(err);
});
app.listen(3000);
```
