# Table of Contents

* [Functions should do one thing](#function-one-thing)

### Functions should do one thing <a name="function-one-thing"></a>

The following function iterates through every client and only performs some action depending on a flag on the clientRecord object.

**Bad:**

```javascript
function emailClients(clients) {
  clients.forEach(client => {
    const clientRecord = database.lookup(client);
    if (clientRecord.isActive()) {
      email(client);
    }
  });
}
```

A composable way to approach this problem would be to use a helper function that returns a `boolean` value depending on `.isActive()`. We can then use the helper function as callback to `clients.filter` and then perform some action for each client that needs to be emailed.

**Good:**

```javascript
function emailActiveClients(clients) {
  clients.filter(isActiveClient).forEach(email);
}

function isActiveClient(client) {
  const clientRecord = database.lookup(client);
  return clientRecord.isActive();
}
```