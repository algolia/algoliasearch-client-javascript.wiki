> ⚠️ all these methods will be completely removed in v4

## client.startQueriesBatch()

To issue multiple queries, use:

```js
client.search([{
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}, {
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}], callback);
```

## client.addQueryInBatch()

To issue multiple queries, use:

```js
client.search([{
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}, {
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}], callback);
```

## client.sendQueriesBatch()

To issue multiple queries, use:

```js
client.search([{
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}, {
  indexName: 'first index',
  query: 'something',
  params: {
    hitsPerPage: 200
  }
}], callback);
```

## client.addUserKeyWithValidity()

You can now use:

```js
client.addUserKey(acls, {
  validity: value,
  maxQueriesPerIPPerHour: value,
  maxHitsPerQuery: value,
  indexes: value
}, callback)
```

## client.addUserKey()

```js
client.addApiKey(['search']);
```

## client.listUserKeys()

```js
client.listApiKeys()
```

## index.addUserKey()

```js
index.addApiKey(['search']);
```

## index.listUserKeys()

```js
index.listApiKeys()
```

## index.addUserKeyWithValidity()

You can now use:

```js
index.addUserKey(acls, {
  validity: value,
  maxQueriesPerIPPerHour: value,
  maxHitsPerQuery: value
}, callback)
```

## forwardToSlaves

`forwardToSlaves` options were renamed to `forwardToReplicas`.