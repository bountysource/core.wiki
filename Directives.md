### Defining a directive
Create a new folder in `app/common/directives`. For example, to define the directive `fooBarBaz`, you would add the directory `app/common/directives/fooBarBaz`.

Define your directive as `app/common/directives/fooBarBaz/fooBarBaz.js`. Define your directive in the `app.directives` module.

```javascript
'use strict';

angular.module('app.directives').directive('fooBarBaz', ['$log', function($log) {
  return {
    link: function() {
      $log.info('fooBarBaz is best directive');
    }
  }
}]);
```

### Directive templates

Add templates to `app/common/directives/[directiveName]/templates`.