### Defining a filter

Add filters to `app/common/filters/[filterName].js`. For example, to add the filter `foo`, create `app/common/filters/foo.js`. Define your filter in the `app.filters` module.

```javascript
'use strict'

angular.module('app.filters').filter('foo', ['$log', function($log) {
  return function() {
    $log.info('Hi!');
  };
}]);
```