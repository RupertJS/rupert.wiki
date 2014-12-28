## Q: How do I specify a `template` in Angular UI Router?

Regardless of markup type (e.x.: Jade or HTML), templates are stored in Angular's `$templateCache`. Rupert intelligently stores the template as based off of the template's relative 'feature' directory name.

1. Once Rupert is installed, ensure the Angular toolkit is in place:
    ```shell
    npm install --save rupert-config-angular
    ```

2. Add the UI Router dependency to `/src/client/main.js` (it is built into the Rupert Angular install as the default router/state machine):
    ```javascript
    angular.module('rupert-app', [
        'ui.router'
    ]);
    ```

3. Add the UI Router view directive to `/src/client/index.html` (default index is in Jade markup):
    ```html
    ...
    <body>
      <ui-view></ui-view>
    ...
    ```

4. Create a test feature directory (`/src/client/foo`) with a `foo-template.html` therein:
    ```html
    <h1>{{foo}}</h1>
    ```

5. Appropriately reference the template in `/src/client/main.js`:
    ```javascript
    angular.module('rupert-app', [
        'ui.router',
        'foo.template'
    ]);

    angular.module('rupert-app')
        .config(function($stateProvider) {
            $stateProvider
                .state('some-state', {
                    url: '/some-state',
                    templateUrl: 'foo',
                    controller: function($scope) {
                        $scope.foo = 'bar';
                    }
                });
        });
    ```

...and route `/#/some-state` should show text 'bar' in a large font. 

Note that this is a trivial example and route declarations/controllers should be broken out into their respective individual files for production.