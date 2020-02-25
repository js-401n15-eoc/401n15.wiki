## Event Driven Programming
1. nearly everything in the world operates like this
2. can leverage into the following:
- everything in JS is an object
- most actions in JS are event driven (UI events, express routes, model lifecycle hooks, React)

## Emitting Events
Example (express-server.js):
```
let SQL = "DELETE FROM sometable WHERE id = $1"
let values = [request.query.id];
client.query(SQL, values)
  .then( results => {
    emit('delete', request.query.id);
    res.send('Record Deleted')
  });
```

some-other-module.js
```
// Whenever the "delete" event has been emitted anywhere in my code base
// Run this function
events.on('delete', (data) => {
    sendEmail({
        to: 'admin@here.com',
        subject: 'Someone deleted part of the database',
        body: `Record id: ${data} was removed`
    });
});
```

[Node JS Docs: Events](https://nodejs.org/api/events.html)
