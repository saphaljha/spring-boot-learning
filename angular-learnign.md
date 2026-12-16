# Installation to first program in angluar


## installation in windows:

1. install the node js first
2. run below command to install the angular
   ```cmd
   npm install -g @angular/cli
   ```
4. run below to check the version and confirm the isntallation
  ```cmd
 ng version
```
6. if it will not shop the version or ng not found the run the install again and run the below command:
  ```cmd
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";" + (npm config get prefix), "User")

```

7. then again check the version, it will work and output will be like this:
![Uploading image.png…]()


## Before start the program lets some interesting facts about the spring boot:

Angular is preferred alongside Spring Boot for enterprise applications because both enforce strict architectural conventions, static typing, and built-in dependency injection, making large, multi-team codebases predictable and easy to maintain.
While React works well with Spring Boot and is widely used in enterprises, Angular mirrors Java and Spring Boot’s design philosophy much more closely.

1. Why Angular Pairs Naturally with Spring Boot (Java)

Java developers transitioning to or collaborating on the frontend find Angular familiar because both ecosystems share core engineering patterns:
• TypeScript vs. Java: Angular requires TypeScript, which brings static typing, interfaces, classes, and decorators (like @Component and @Injectable). This closely mirrors Java’s object-oriented structure and Spring Boot’s annotations (@RestController, @Service). React allows JavaScript or TypeScript, making typing optional.
• Built-in Dependency Injection (DI): Spring Boot is built around Inversion of Control (IoC) and Dependency Injection. Angular is the only major frontend framework with a native, hierarchical DI system built in, allowing developers to inject services into components the exact same way they inject repositories into Spring services.
• Consistent Mental Model: Because both frontend and backend follow OOP and modular patterns, full-stack Java/Angular teams can switch between layers without changing how they structure code.

# Why Enterprises Favor Angular Over React

| Feature | Angular (Full Framework) | React (UI Library) | Enterprise Impact |
| :--- | :--- | :--- | :--- |
| **Architecture & Structure** | **Opinionated:** Enforces a standard folder layout, CLI, and coding patterns across all apps. | **Flexible:** Teams must choose their own folder structure and state patterns. | New developers can join any Angular project and immediately understand where everything lives. |
| **Core Tooling** | **Batteries-included:** Routing, HTTP client, form validation, and testing tools come built in. | **Ecosystem-dependent:** Requires picking and maintaining third-party libraries (e.g., React Router, Axios, Redux). | Eliminates "decision fatigue" and prevents third-party library abandonment over a 5–10 year lifespan. |
| **Upgrades & Maintenance** | Synchronized major releases every 6 months with automated migration tools (`ng update`). | Core library updates are smooth, but third-party ecosystem packages often break or fall out of sync. | Predictable long-term maintenance and security patching for large enterprise systems. |
| **Complex Forms & Data** | Built-in **Reactive Forms** and **RxJS** for handling heavy data streams, complex validation, and real-time updates. | Requires external libraries (like React Hook Form + Zod + TanStack Query) to match the same capabilities. | Banking, insurance, and ERP apps rely heavily on massive, multi-step forms where Angular excels out of the box. |



## Start with the first program

- lets build a project first:

  ```cmd
  ng new auth-app
  ```

- run the project

```cmd
ng serve --open
```

### Now for features we have to build the components like modular system, command for creating auth component, this is custom component we are creating:
```cmd
ng generate component auth

```
this is a short command of this: "ng g c"

This will create a new custom module name "auth"

What just happened?
Angular created a folder src/app/terms/ with 4 files inside it:
• terms.component.html → Your HTML layout (what the user sees)
• terms.component.css → Your styling for this page
• terms.component.ts → The TypeScript class that controls this page
• terms.component.spec.ts → Automated tests (we can ignore this for now)

--------------
Learning:

AngularJS is a JavaScript framework.

It can be added to an HTML page with a <script> tag. AngularJS extends HTML attributes with Directives, and binds data to HTML with Expressions.

- AngularJS is perfect for Single Page Applications (SPAs).   

AngularJS is a JavaScript Framework
AngularJS is a JavaScript framework written in JavaScript.

AngularJS is distributed as a JavaScript file, and can be added to a web page with a script tag:
```html
<!DOCTYPE html>
<html lang="en-US">
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">
  <p>Name : <input type="text" ng-model="name"></p>
  <h1>Hello {{name}}</h1>
</div>

</body>
</html>
```


AngularJS extends HTML with ng-directives.
The **ng-app** directive defines an AngularJS application.
The **ng-model** directive binds the value of HTML controls (input, select, textarea) to application data.
The **ng-bind** directive binds application data to the HTML view.

Example: 
```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">
  <p>Name: <input type="text" ng-model="name"></p>
  <p ng-bind="name"></p>
</div>

</body>
</html>
```

- he ng-app directive tells AngularJS that the <div> element is the "owner" of an AngularJS application.
- The ng-model directive binds the value of the input field to the application variable name.
- The ng-bind directive binds the content of the <p> element to the application variable name.

## AngularJS Directives
- The ng-init directive initializes AngularJS application variables.

```html
<div ng-app="" ng-init="firstName='John'">
   <p>The name is <span ng-bind="firstName"></span></p>
</div>
```

Alternatively with valid HTML:

```html
<div data-ng-app="" data-ng-init="firstName='John'">
   <p>The name is <span data-ng-bind="firstName"></span></p>
</div>
```

## AngularJS Expressions

AngularJS expressions are written inside double braces: {{ expression }}. 
AngularJS will "output" data exactly where the expression is written:

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">
  <p>My first expression: {{ 5 + 5 }}</p>
</div>

</body>
</html>
```


## AngularJS Applications
- AngularJS modules define AngularJS applications.
- AngularJS controllers control AngularJS applications.
- The ng-app directive defines the application, the ng-controller directive defines the controller.

Example
```java
<div ng-app="myApp" ng-controller="myCtrl">

First Name: <input type="text" ng-model="firstName"><br>
Last Name: <input type="text" ng-model="lastName"><br>
<br>
Full Name: {{firstName + " " + lastName}}

</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstName= "John";
  $scope.lastName= "Doe";
});
</script>
```



------
Angular directive list and uses :

--
ng-app / data-ng-app
ng-init / data-ng-init
ng-bind / data-ng-bind








 
