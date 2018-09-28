# Welcome to Hongkun Jin Wiki ICP6 page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1 <br>
Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---
## ICP-6  Make changes to the template to display

* Code Link: [ICP6_Code](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP6/Source/www)

* YouTube Link: 12312312

* Abdroid debug app link: https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP6/Source/Androidbuild
---

## 1. Login Page with [ username, password] fields, buttons [login] and [new user?], which takes to the register page.

### Login button and Icon

```html
      <ion-header-bar class="bar-dark" ng-controller="TodoCtrl">
        <h1 class="title">Todo</h1>
        <button menu-toggle="left" class="button button-icon icon ion-person" ng-repeat="task in tasks">
        <i></i>Welcome, {{task.title}}
        </button>
        <a class="button button-icon" ng-click="newTask()">
          <i class="icon ion-log-in"></i>Login
        </a>
      </ion-header-bar>
```
* I set the button in the `header bar` on the right, it will jump to the login page after click the button login. ( The icon I use for this button is `ion-log-in`

![1blankP](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP6/Documentation/Screenshots/1blankP.png)
* `APP Deploying` The main page with the login button

### Login page `Username` , `Password` , `Forgot Password?`, `New Users` and `Login` button.

```html
<div class="list">
        <label class="item item-input">
          <span class="input-label">Username:</span>
          <input type="text" ng-model="task.title">
        </label>
        <label class="item item-input">
          <span class="input-label">Password:</span>
          <input type="password">
        </label>
      </div>
      <div class="list">
        <button class="button button-clear button-positive">
          Forgot Password?
        </button>
        <button class="button button-clear button-positive"style="left: 50px" ng-click="signup()">
          New User?
        </button>
      </div>
      <div class="padding">
        <button type="submit" class="button button-block button-positive" ng-click="closeNewTask()">Login</button>
      </div>
```
* Very obvious that the code I used for these button and text field.

![22login](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP6/Documentation/Screenshots/22loginP.png)
* `APP Deploying` The login page


### How login button connect to the login page

```javascript
$ionicModal.fromTemplateUrl('views/login.html', function (modal) {
      $scope.taskModal = modal;
    }, {
        scope: $scope,
        animation: 'slide-in-up'
      });
      $scope.newTask = function () {
        $scope.taskModal.show();
       };
```
* Use `newTask` function to show the page


### Button `New User?` in login page link to the new page of registration. 

```javascript
$ionicModal.fromTemplateUrl('views/register.html', function (modal) {
      $scope.signupModal = modal;
    }, {
      scope: $scope,
      animation: 'slide-in-up'
    });
    $scope.signup = function () {
      $scope.signupModal.show();
    };
```
* Use `signup` function to show the page

## 2. Register Page with [Username, first name, Last name, Password, Confirm password] fields and [Register] button

### Html design for register page

```html
      <div class="content has-header">
        <div class="list">
          <label class="item item-input item-stacked-label">
            <span class="input-label">First Name</span>
            <input type="text" placeholder="" ng-model="task.title">
          </label>
          <label class="item item-input item-stacked-label">
            <span class="input-label">Last Name</span>
            <input type="text" placeholder="">
          </label>
          <label class="item item-input item-stacked-label">
            <span class="input-label">Username</span>
            <input type="text" placeholder="">
          </label>
          <label class="item item-input item-stacked-label">
            <span class="input-label">Email</span>
            <input type="text" placeholder="">
          </label>
          <label class="item item-input item-stacked-label">
            <span class="input-label">Password</span>
            <input type="password" placeholder="">
          </label>
          <label class="item item-input item-stacked-label">
            <span class="input-label">Confirm password</span>
            <input type="password" placeholder="">
          </label>
        </div>
```
* Use the ionic text field and button design for the page.

![3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP6/Documentation/Screenshots/3registerP.png)
* `APP Deploying` The register page

### register button JS

```javascript
    $scope.closeall = function () {
      $scope.signupModal.hide();
      $scope.taskModal.hide();
    };
```
* Button click to close the register and login page

![4](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP6/Documentation/Screenshots/4loginBandHellosidebar.png)
* `APP Deploying` The sidemenu show the login user info when you click the `Welcome, user` button on the left top.

---

## Karma & Jasma unit testing: 

### Open the ndoe terminal to the root folder and then type `karma start karma.conf.js`

![5](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP6/Documentation/Screenshots/5karma.png)
* `Unit Testing`  karma start successfully.
---
## References
* [Framework Documentation](https://ionicframework.com/docs/intro/tutorial/)
* [Ionic-1 Tutorials](https://www.youtube.com/watch?v=0jamhGf-8ww&list=PLYxzS__5yYQljbuGjaeugpqs9U07gS5P5&index=1)
---
## Thank you
`Edited by Hongkun Jin (Max)`