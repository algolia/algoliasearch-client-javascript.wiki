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

## index.deleteByQuery()

This feature is replaced by `index.deleteBy`. `deleteBy` only accepts an object with searchParameters as its first argument.

```js
index.deleteBy({
  query: 'something',
}, callback);
```

This new method is implemented in an atomic way on our side, instead of browsing and deleting at the client-side before, so there might be differences possible in what exactly get deleted.

To delete all objects in an index, you can use `clearIndex`, as before:

```js
index.clearIndex(callback);
```

## similarSearch

This feature is now part of the regular search method. So you can replace the usage by: 

```js
index.search({
  similarQuery: 'whatever-query-you-need',
}, callback);
```

## forwardToSlaves

`forwardToSlaves` options were renamed to `forwardToReplicas`.