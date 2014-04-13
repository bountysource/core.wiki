Stop redefining nav tab logic everywhere! Use the 'NavElement' factory and 'navElement' directive to make all of our lives easier.

Markup:
```html
<ul class='nav nav-tabs' ng-controller="ExampleNavTabsController">
    <li ng-repeat="navElement in navElements" nav-element="navElement"></li>
</ul>
```

Javascript:
```javascript
angular.module('app').controller('ExampleNavTabsController', function($scope, $q, $timeout, NavElement) {

    // Simulated asynchronous auth check.
    var deferredAccountManageTest = $q.defer();
    $timeout(function() { deferredAccountManageTest.resolve(true) }, 500);

    $scope.navElements = [
        // Single path match
        new NavElement('Home', '/'),

        // Multiple path match, using both string and RegExp
        new NavElement('Issues', ['/issues', /^\/issues\/\d+$/]),

        // Hidden until promise resolved with `true`
        new NavElement('Manage Account', '/manage_account', deferredAccountManageTest.promise)
    ];

});
```
