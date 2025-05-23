## **The StartApp Team Learns to Structure Their Project**

---

### **Scene: Organizing for Growth**

StartApp’s little Task Manager app is getting more popular. The code is getting bigger. Sara, Mike, and Lina want to add more features, but things are getting a bit messy.

**Mike:**
“Our app’s logic is growing fast. If we keep putting everything into one big file, it’ll be impossible to maintain. AngularJS has something called ‘modules’—maybe it can help us organize?”

**Sara:**
“Yeah! I saw in the docs that modules let us group related parts of the app together, almost like folders for code.”

---

## **What is an AngularJS Module?**

* A **module** is a container for different parts of an AngularJS app—controllers, services, filters, directives, etc.
* It helps **organize** code, especially as apps get bigger.

---

### **1. Creating a Module**

Sara reads:

> “To create a module, use `angular.module('moduleName', [])`.”

The team names their app **taskApp**:

```html
<div ng-app="taskApp">
  <!-- App content here -->
</div>

<script>
  var app = angular.module('taskApp', []);
</script>
```

* `ng-app="taskApp"` tells AngularJS to use the module named `taskApp`.
* The empty array `[]` means this module has no dependencies (for now).

---

### **2. Adding a Controller to the Module**

**Mike:**
“Let’s add a controller inside our module.”

```html
<div ng-app="taskApp" ng-controller="taskCtrl">
  <p>{{ message }}</p>
</div>

<script>
  var app = angular.module('taskApp', []);
  app.controller('taskCtrl', function($scope) {
    $scope.message = "Organized and ready!";
  });
</script>
```

Now the controller is attached to `taskApp`.
The app stays clean, and the controller can be reused or moved if needed.

---

### **3. Why Use Modules? (Team Discussion)**

* **Sara:** “We can split our code into logical pieces. Maybe one module for tasks, another for user profiles?”
* **Lina:** “If we want to add new features later—like notifications—we just add a module instead of rewriting everything.”
* **Mike:** “Modules also help when testing or reusing code across projects.”

---

### **4. Naming and Best Practices**

**Mike:**
“Let’s use short, meaningful names for our modules, and keep all related controllers, services, and directives grouped together.”

Sara creates a new module for notifications:

```js
var notifModule = angular.module('notifications', []);
```

Then she could include `notifications` as a dependency if needed:

```js
var app = angular.module('taskApp', ['notifications']);
```

---

### **5. Real-World Example: Growing the App**

Suppose later, the team adds **user authentication** as a new module:

```js
var authModule = angular.module('auth', []);
```

Now, their main app can include all the features it needs:

```js
var app = angular.module('taskApp', ['notifications', 'auth']);
```

**Sara:**
“Each team member can work on a module separately—no stepping on each other’s toes!”

---

### **6. Recap: What Did the Team Learn?**

* **Modules** are the foundation for every AngularJS app.
* They **organize** code and make it easier to scale, test, and collaborate.
* As the app grows, **modules keep it tidy** and maintainable.

---

### **Try It Yourself:**

Here’s a quick app using a module and a controller:

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
</head>
<body>
<div ng-app="taskApp" ng-controller="taskCtrl">
  <h2>Team Message</h2>
  <p>{{ message }}</p>
</div>

<script>
  var app = angular.module('taskApp', []);
  app.controller('taskCtrl', function($scope) {
    $scope.message = "Modules make organizing easy!";
  });
</script>
</body>
</html>
```

Try it live in the [[W3Schools TryIt Editor](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_modules)](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_modules).

---

### **Looking Ahead**

**Mike:**
“Now that our app is modular, let’s learn about controllers and services. We can keep everything in its place as the codebase grows.”

**Sara:**
“I’m ready—let’s dive into controllers next!”