AlgoliaSearch JavaScript client V3 is not backward compatible with V2.

If you have any issue, please contact our team at <support@algolia.com>.

## V3 usage

The latest V3 release can always be found at [//cdn.jsdelivr.net/algoliasearch/3/algoliasearch.min.js](//cdn.jsdelivr.net/algoliasearch/3/algoliasearch.min.js), you can now use [module loaders](#umd-compatibility).

```js
// No more `new AlgoliaSearch(..)` constructor
var client = algoliasearch('applicationID', 'apiKey', opts);
var index = client.initIndex('indexName');

// Callback convention: callback is always the last parameter
index.search('something', {hitsPerPage: 42}, function(err, content) {
  // Error convention:
  // err is `null` if success or an `Error` object if failure
  // content contains the results if no error
  console.log(err, content);
});
```

Are you using the `AlgoliaSearchHelper`? Then read [AlgoliaSearchHelper](#algoliasearchhelper) usage.

## Table of contents

1. [Important breaking changes](#important-breaking-changes): what you need to modify
  - [Initialization](#initialization)
  - [New callback convention](#callback-convention)
  - [New function signatures](#changed-function-signatures)
  - [AlgoliaSearchHelper](#algoliasearchhelper) usage
1. [Other breaking changes](#other-breaking-changes)
1. [New features](#new-features)
  - [UMD compatibility](#umd-compatibility) (and [browserify](#browserify))
  - [Promises](#promises)
1. [Fixes](#fixes)
1. [Misc](#misc)
1. [Can I still use V2?](#can-i-still-use-v2)

## Important breaking changes

### Initialization

**V2**
```js
new AlgoliaSearch(applicationID, apiKey, opts);
```

**V3**
```js
algoliasearch(applicationID, apiKey, opts);
```

Calling `algoliasearch(..)` without an `applicationID` or `apiKey` will now `throw` an `Error`.

If you were providing some options in `opts`, continue reading.

#### Removed initialization `opts`

- `opts.dsnHost` - Used to specify a particular [Distributed Search Network](https://www.algolia.com/dsn) host.
 - use `opts.hosts: [dsnHost, host, host]` if you really need it
- `opts.dsn` - Used to enable/disable [DSN](https://www.algolia.com/dsn) on the client. Now done automatically
 - use `opts.hosts: [host, host]` if you really need it
- `opts.jsonp` - Used to force/disable JSONP fallback. The client is now smart enough to automatically do the switch efficiently.

#### Renamed initialization `opts`

- `opts.requestTimeoutInMs` is now `opts.timeout`
- `opts.method` is now `opts.protocol`

#### initialization `opts` behavior change

- `opts.protocol` (in V2 `opts.method`) must be used as `http:` or `https:`
- `opts.hosts`
 - If you pass a hosts list to the JavaScript client it will be used without any changes
 - In V2 we cloned and modified the provided hosts list: shuffling and adding a DSN host. This is no more the case

### AlgoliaSearchHelper

The AlgoliaSearchHelper was removed and put into a [separate library](https://github.com/algolia/algoliasearch-helper-js).

If you were using the AlgoliaSearchHelper, please see the [corresponding project](https://github.com/algolia/algoliasearch-helper-js) for how to use it.

Here's a simple example:

```html
<script src="//cdn.jsdelivr.net/algoliasearch/3/algoliasearch.min.js"></script>
<script src="//cdn.jsdelivr.net/algoliasearch.helper/1/algoliasearch.helper.min.js"></script>
<script>
var client = algoliasearch('GKDHJFHGN', 'kfhjd02dsfklh');

var helper = algoliasearchHelper(client, 'myMainIndex', { 
  facets : ['mainCharacterFirstName', 'year'],
  disjunctiveFacets : ['producer']
});

helper.addDisjunctiveRefine('director', 'Clint Eastword');
helper.addDisjunctiveRefine('director', 'Sofia Coppola');

helper.addRefine('year', '2003');

helper.search('', {}, function(err, content) {
  console.log(err, content);
});
</script>
```

### Callback convention

**V2**
```js
index.search(query, function(success, content) {
  // success `true` or `false`
  // content is either the results or an error message
}, params);
```

**V3**
```js
index.search(query, params, function(err, content) {
  // err `null` or `Error` object (with a `message` property)
  // content contains the results if no error
});
```

All asynchronous methods are now using these two conventions:
- callback is always the last parameter
- callback is called with `cb(err, content)` to comply to the [popular asynchronous JavaScript convention](http://blog.izs.me/post/59142742143/designing-apis-for-asynchrony)

You can also use [promises](#promises)

### Changed function signatures

Due to the change in the [callback convention](#callback-convention), we modified these functions:

- **`index.search`**
  - V2: index.search(query[, callback|params, delay])
  - V3:
    - index.search(query[, cb])
    - index.search(query[, params, cb])
    - index.search(params[, cb]) where `params.query` is filled
    - We removed the `delay` param. Delaying can be done on your side using [lodash.debounce](https://lodash.com/docs#debounce)
    - index.search is an important function, we made it so it can be used in multiple ways
- `client.getLogs`
  - V2: `client.getLogs(cb[, offset, length])`
  - V3: `client.getLogs([offset, length, cb])`
- `client.listIndexes`
  - V2: client.listIndexes(cb[, page])
  - V3: client.listIndexes([page, cb])
- `client|index.addUserKeyWithValidity`
  - V2: client|index.addUserKeyWithValidity(acls, validity, maxQueriesPerIPPerHour, maxHitsPerQuery, cb)
  - V3: client|index.addUserKeyWithValidity(acls, {validity, maxQueriesPerIPPerHour, maxHitsPerQuery}[, cb])
- `client.sendQueriesBatch`
  - V2: client.sendQueriesBatch(cb, delay)
  - V3: client.sendQueriesBatch([cb])
  - We removed the `delay` parameter. Delaying can be done on your side using [lodash.debounce](https://lodash.com/docs#debounce).
- `index.addObject`
  - V2: index.addObject(content[, callback, objectID])
  - V3: index.addObject(content[, objectID, callback])
- `index.getObject`
  - V2: index.getObject(objectID[, callback, attributes])
  - V3: index.getObject(objectID[, attrs, callback])
- `index.browse`
  - V2: index.browse(page, cb[, hitsPerPage])
  - V3: index.browse(page[, hitsPerPage, cb])

## Other breaking changes

### Removed globals

These globals were removed and will `throw` if you use them:
- `window.AlgoliaSearch`
- `window.AlgoliaSearchHelper` (see [AlgoliaSearchHelper](#algoliasearchhelper))
- `window.ALGOLIA_VERSION` => `algoliasearch.version`

There's now only one exported global function: `algoliasearch`,
see [UMD compatibility](#umd-compatibility) to know more.

### Removed [JSON2.js](https://github.com/douglascrockford/JSON-js)

In V2 we were previously including [JSON2.js](https://github.com/douglascrockford/JSON-js) as part
of our build.

This was done to support [browsers like IE7](http://caniuse.com/#feat=json).

If you still need to support browsers not providing `JSON.*` functions, use this:

```html
<!--[if lte IE 7]>
<script src="//cdnjs.cloudflare.com/ajax/libs/json2/20140204/json2.min.js"></script>
<![endif]-->
```

## New features

### [UMD](https://github.com/umdjs/umd#umd-universal-module-definition) compatibility

We now support all [major module loaders](https://github.com/umdjs/umd#umd-universal-module-definition).

So that you can use our client with:
- [RequireJS](http://requirejs.org/)
- [CommonJS](http://en.wikipedia.org/wiki/CommonJS) and [browserify](http://browserify.org/)

If you are not using any module loader, no problem it will export the `algoliasearch` property on the `window` object.

#### Browserify

Being CommonJS compatible means that you can now:

```sh
npm install algoliasearch --save
```

```js
var algoliasearch = require('algoliasearch');
var client = algoliasearch('applicationID', 'apiKey');
var index = client.initIndex('indexName');
index.search('something', function(err, content) {
  console.log(err, content);
});
```

### Promises

The JavaScript client now supports both promises and callbacks for asynchronous calls.

```js
var algoliasearch = require('algoliasearch');
var client = algoliasearch('applicationID', 'apiKey');
var index = client.initIndex('indexName');

index.search('something')
  .then(function success(content) {
    console.log('Success', content);
  })
  .catch(function failure(err) {
    console.log('Failure', err);
  });
```

The promise implementation is the native `Promise` from the browser or [jakearchibald/es6-promise](https://github.com/jakearchibald/es6-promise/) for browsers not supporting the [Promise object](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise).

When using the [jQuery build](/algolia/algoliasearch-client-js#jquery-angularjs), you will get a [jQuery promise](https://api.jquery.com/promise/).

When using the [AngularJS build](/algolia/algoliasearch-client-js#jquery-angularjs), you will get an [AngularJS promise](https://api.jquery.com/promise/).

#### callback AND promise?

No.

If you pass a callback, you won't get a promise. If no callback passed, you get a promise.

## Fixes

- IE10 now uses XHR instead of XDR
- Do not retry when server sends 4xx or 1xx
- Distinguish jQuery timeout from error
- Distinguish AngularJS timeout from error
- Retry with JSONP when AngularJS or jQuery error on request

## Misc

The JavaScript client is now [fully tested](https://github.com/algolia/algoliasearch-client-js/tree/master/test) in [many browsers](https://saucelabs.com/u/algoliasearch-js).

Our builds are done with [browserify](https://github.com/substack/node-browserify).

## Can I still use V2?

Yes. If you are using the V2 of our JavaScript client and do not want to upgrade then you can stick to V2.

We have a [V2 branch](https://github.com/algolia/algoliasearch-client-js/tree/V2) where we will publish critical updates. They will then be pushed to [jsDelivr](http://www.jsdelivr.com/#!algoliasearch).