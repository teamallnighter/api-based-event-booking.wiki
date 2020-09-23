## Adding Types

### Adding Custom Types

```javascript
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
```

Using '_id' for mongo and adding '!' after as it is NOT nulllable. 


```javascript
   type RootQuery {
                events: [Event!]!
            }
```

this tells graphql that we dont want to bring a String but the Event type. 


```javascript
            type RootMutation {
                createEvent(name: String): Event
            }
```

Same with mutation

What a mutation looks like:

```json
mutation {
  createEvent(eventInput: {title: "Fart Sounds", description: "Its the sounds of farts", price: 70.00, date: "2020-09-23T04:36:28.307Z"}) {
    title
    description
  }
}
```

Query:

```json
query{
  events{
    _id
    title
    description
    price
  }
}
```