## **The StartApp Team Goes Online**

---

### **Scene: The App Needs Real Data**

The Task Manager is working well, but all the data is still hardcoded in the controllers. The client sends a request:

> “Can the app load tasks from our server and let users add new tasks that save remotely?”

**Sara (Junior Dev):**
“I saw that AngularJS has a `$http` service for making AJAX calls. That’s how we can connect our app to APIs!”

**Mike (Team Lead):**
“Great! Let’s try it out and show live data from the server.”

---

## **What is AngularJS `$http`?**

* `$http` is a built-in AngularJS service for making HTTP requests (GET, POST, etc.).
* You can use it to load data from a server, send new data, update, or delete.

---

## **1. Loading Data With `$http.get()`**

Suppose you have a `tasks.json` file or API endpoint that returns:

```json
["Design logo", "Setup database", "Write docs"]
```

**Controller:**

```js
app.controller('taskCtrl', function($scope, $http) {
  $http.get("tasks.json")
    .then(function(response) {
      $scope.tasks = response.data;
    });
});
```

**HTML:**

```html
<ul>
  <li ng-repeat="t in tasks">{{ t }}</li>
</ul>
```

**Result:**
The list displays data fetched from the server. If the JSON file or API changes, the app updates!

---

## **2. Sending Data With `$http.post()`**

**Mike:**
“Let’s let users add a new task and send it to the server.”

```js
app.controller('addTaskCtrl', function($scope, $http) {
  $scope.newTask = "";
  $scope.addTask = function() {
    if ($scope.newTask) {
      $http.post("add_task.php", {task: $scope.newTask})
        .then(function(response) {
          alert("Task added!");
          $scope.newTask = "";
        });
    }
  };
});
```

**HTML:**

```html
<input ng-model="newTask">
<button ng-click="addTask()">Add Task</button>
```

> *Assume `add_task.php` is a backend script that handles the POST request.*

---

## **3. Handling Errors and Responses**

**Sara:**
“What if something goes wrong, like the server is down?”

**Controller:**

```js
app.controller('taskCtrl', function($scope, $http) {
  $http.get("tasks.json")
    .then(function(response) {
      $scope.tasks = response.data;
    }, function(error) {
      $scope.error = "Could not load tasks.";
    });
});
```

**HTML:**

```html
<div ng-show="error">{{ error }}</div>
<ul>
  <li ng-repeat="t in tasks">{{ t }}</li>
</ul>
```

---

## **4. Why Use `$http`? (Team Discussion)**

* **Sara:** “No need for jQuery’s `$.ajax` or manual XMLHttpRequests!”
* **Mike:** “Clean, promise-based, and works seamlessly with our scope.”
* **Lina:** “Our app can now use live data and update instantly for users.”

---

## **5. Quick Challenge: Load and Filter Users**

> Can you load a list of users from `users.json` and let users search the list?

**Solution:**

```js
app.controller('userCtrl', function($scope, $http) {
  $http.get("users.json").then(function(response) {
    $scope.users = response.data;
  });
});
```

```html
<input ng-model="search">
<ul>
  <li ng-repeat="u in users | filter:search">{{ u.name }}</li>
</ul>
```

---

## **6. Full Example: Fetching Tasks From the Server**

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
</head>
<body>
<div ng-app="taskApp" ng-controller="taskCtrl">
  <h2>Tasks from Server</h2>
  <div ng-show="error">{{ error }}</div>
  <ul>
    <li ng-repeat="t in tasks">{{ t }}</li>
  </ul>
</div>
<script>
  var app = angular.module('taskApp', []);
  app.controller('taskCtrl', function($scope, $http) {
    $http.get("tasks.json")
      .then(function(response) {
        $scope.tasks = response.data;
      }, function(error) {
        $scope.error = "Could not load tasks.";
      });
  });
</script>
</body>
</html>
```

> **Tip:** For local testing, you’ll need a real API or a static JSON file and a simple web server.

Try it live in the [[W3Schools AngularJS TryIt Editor](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_http)](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_http).

---

## **Key Takeaways**

* **\$http** makes AJAX easy in AngularJS for loading and saving data.
* It works seamlessly with `$scope`—bind server data directly to your view!
* Handles both success and error cases using promise `.then()`.

---

### **Team Conclusion**

**Mike:**
“Our app is truly dynamic and connected to the outside world!”

**Sara:**
“Next, let’s try AngularJS routing to move between pages without a full reload.”