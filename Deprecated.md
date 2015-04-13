## client.startQueriesBatch()

To issue multiple queries, use:

```js
client.search({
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
});
```

## client.addQueryInBatch()

To issue multiple queries, use:

```js
client.search({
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
});
```

## client.sendQueriesBatch()

To issue multiple queries, use:

```js
client.search({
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
});
```