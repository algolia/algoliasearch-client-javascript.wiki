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

## index.addObject()

All singular methods like `index.addObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
const obj = {
  objectId: 'some-object',
  // more things
};

index.addObjects([obj]);
```

## index.addObject(obj)

All singular methods like `index.addObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
const obj = {
  objectId: 'some-object',
  // more things
};

index.addObjects([obj]);
```

## index.partialUpdateObject(obj)

All singular methods like `index.partialUpdateObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
const obj = {
  objectId: 'some-object',
  // more things
};

index.partialUpdateObjects([obj]);
```

## index.saveObject(obj)

All singular methods like `index.saveObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
const obj = {
  objectId: 'some-object',
  // more things
};

index.saveObjects([obj]);
```

## index.deleteObject(objectID)

All singular methods like `index.deleteObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
index.deleteObjects([objectID]);
```

## index.getObject(objectID)

All singular methods like `index.getObject` are replaced by their plural version. This simply means that you can wrap the single object in an array, and it will work as before: 

```js
index.getObjects([objectID]);
```