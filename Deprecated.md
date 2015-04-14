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
  validity,
  maxQueriesPerIPPerHour,
  maxHitsPerQuery
}, callback)
```

## index.addUserKeyWithValidity()

You can now use:

```js
index.addUserKey(acls, {
  validity,
  maxQueriesPerIPPerHour,
  maxHitsPerQuery
}, callback)
```