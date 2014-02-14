### Defining a service

Add services to `app/common/services/[serviceName].js`. For example, to add the service `foo`, create `app/common/services/foo.js`. Define your service in the `app.services` module.

```javascript
'use strict'

angular.module('app.services').filter('foo', ['$log', function($log) {
  this.bar = function() {
    $log.info('Hi!');
  };
}]);
```