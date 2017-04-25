## Angular Style Guide

> https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md

## Service
```js
(function() {
  angular
    .module('mean.system')
    .factory('userService', userService);

  userService.inject = ['$http'];

  /**
   * UserService for api requests,...
   * @param {object} $http
   * @returns {object} userService Object
   */
  function userService($http) {
    return {
      signUp: data => $http.post('url', data)
    };
  }
}());

```

## Controllers
```js
(function() {
  angular
    .module('mean.system')
    .controller('SignUpController', SignUpController);

  SignUpController.inject = ['$cookies', '$location', 'AvatarService', 'userService'];

  /**
   * SignUp Controller for signup form
   * @param {object} $cookies
   * @param {object} $location
   * @param {object} AvatarService
   * @param {object} userService
   * @return {void}
   */
  function SignUpController($cookies, $location, AvatarService, userService) {
    const vm = this;
    vm.signUp = () => {}
  }
}());

```
# $routeProvider Configuration
```js
when('/signup', {
  templateUrl: '/views/signup.html',
  controller: 'SignUpController',
  controllerAs: 'signupCtrl'
})
```
# singup.html template
```js
ng-model="signupCtrl.name"
ng-click="signupCtrl.signUp()"
```