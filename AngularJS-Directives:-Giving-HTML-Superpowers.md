<h2><strong>The StartApp Team Unlocks the Secrets of Directives</strong></h2>
<hr>
<h3><strong>Scene: Team Brainstorming – How Can HTML Do More?</strong></h3>
<p>After a busy week, the StartApp team (Sara, Mike, and Lina) wants to add new features: hide and show alerts, create dynamic lists, and build smart forms. They notice lots of mysterious <code inline="">ng-</code> attributes in AngularJS examples.</p>
<p><strong>Sara:</strong><br>
“I keep seeing <code inline="">ng-model</code>, <code inline="">ng-repeat</code>, <code inline="">ng-show</code> in code. What are these for?”</p>
<p><strong>Mike (reading):</strong><br>
“These are called AngularJS <strong>directives</strong>. They give normal HTML elements new abilities—sort of like HTML with superpowers!”</p>
<p><strong>Lina:</strong><br>
“Cool! So, we can use these to build smarter UIs with less code?”</p>
<hr>
<h2><strong>What is an AngularJS Directive?</strong></h2>
<ul>
<li>
<p><strong>Directives</strong> are special attributes (they usually start with <code inline="">ng-</code>) that tell AngularJS to do something special with a DOM element.</p>
</li>
<li>
<p>They extend HTML with custom behavior.</p>
</li>
</ul>
<hr>
<h2><strong>The Team Tries Out Common Directives</strong></h2>
<h3><strong>1. <code inline="">ng-app</code> – Bootstrapping AngularJS</strong></h3>
<p>They already use <code inline="">ng-app</code> to declare the AngularJS application:</p>
<pre><code class="language-html">&lt;div ng-app="taskApp"&gt;
  &lt;!-- AngularJS is active here --&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h3><strong>2. <code inline="">ng-init</code> – Initialize Data</strong></h3>
<p>Sara wants to pre-fill some data for quick demos:</p>
<pre><code class="language-html">&lt;div ng-app ng-init="greeting='Hi there!'; score=42"&gt;
  &lt;p&gt;{{ greeting }}&lt;/p&gt;
  &lt;p&gt;Score: {{ score }}&lt;/p&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h3><strong>3. <code inline="">ng-model</code> – Two-way Binding with Forms</strong></h3>
<p>They revisit their live greeting feature:</p>
<pre><code class="language-html">&lt;input ng-model="userName" placeholder="Type your name"&gt;
&lt;p&gt;Hello, {{ userName }}!&lt;/p&gt;
</code></pre>
<p><strong>Result:</strong> The page updates as soon as the user types.</p>
<hr>
<h3><strong>4. <code inline="">ng-repeat</code> – Listing Data</strong></h3>
<p>Mike wants to show the team’s top tasks:</p>
<pre><code class="language-html">&lt;div ng-app ng-init="tasks=['Design','Develop','Deploy']"&gt;
  &lt;ul&gt;
    &lt;li ng-repeat="t in tasks"&gt;{{ t }}&lt;/li&gt;
  &lt;/ul&gt;
&lt;/div&gt;
</code></pre>
<p><strong>Result:</strong> A list displays all three tasks automatically.</p>
<hr>
<h3><strong>5. <code inline="">ng-show</code> and <code inline="">ng-hide</code> – Showing and Hiding Elements</strong></h3>
<p>Lina needs to show a warning only if the user leaves the name blank:</p>
<pre><code class="language-html">&lt;input ng-model="userName" placeholder="Type your name"&gt;
&lt;p ng-show="!userName"&gt;Please enter your name above.&lt;/p&gt;
</code></pre>
<p><strong>Result:</strong> The warning is only visible if the input is empty.</p>
<hr>
<h3><strong>6. <code inline="">ng-disabled</code> – Dynamically Disable Buttons</strong></h3>
<p>Sara wants to disable the “Add Task” button until the input isn’t empty:</p>
<pre><code class="language-html">&lt;input ng-model="newTask" placeholder="New Task"&gt;
&lt;button ng-disabled="!newTask"&gt;Add Task&lt;/button&gt;
</code></pre>
<p><strong>Result:</strong> The button is only enabled when <code inline="">newTask</code> has a value.</p>
<hr>
<h2><strong>Team Discussion: Why Are Directives Useful?</strong></h2>
<ul>
<li>
<p><strong>Mike:</strong> “Directives make our HTML cleaner and smarter. We write less JS, and focus on the UI.”</p>
</li>
<li>
<p><strong>Sara:</strong> “I can build forms and lists without manual DOM updates or event listeners.”</p>
</li>
<li>
<p><strong>Lina:</strong> “It’s easy to prototype! I can show or hide parts of the UI just with attributes.”</p>
</li>
</ul>
<hr>
<h2><strong>Recap Table: Most Useful AngularJS Directives</strong></h2>

Directive | Purpose | Example
-- | -- | --
ng-app | Defines the AngularJS application | <div ng-app="myApp">
ng-init | Initializes variables | <div ng-init="x=10">
ng-model | Two-way binds input to a variable | <input ng-model="name">
ng-repeat | Repeats an element for each item in array | <li ng-repeat="i in items">{{ i }}</li>
ng-show | Shows element if expression is true | <p ng-show="isVisible">Hello</p>
ng-hide | Hides element if expression is true | <p ng-hide="isHidden">Hello</p>
ng-disabled | Disables input/button if expression is true | <button ng-disabled="!inputVal">Go</button>


<hr>
<h2><strong>Quick Team Challenge: Practice with Directives</strong></h2>
<blockquote>
<p>Can you build a checklist that:</p>
<ul>
<li>
<p>Shows a list of tasks (<code inline="">ng-repeat</code>)</p>
</li>
<li>
<p>Lets the user type a new task (<code inline="">ng-model</code>)</p>
</li>
<li>
<p>Disables the “Add” button if the input is empty (<code inline="">ng-disabled</code>)</p>
</li>
<li>
<p>Shows a congratulatory message if the list has more than 3 tasks (<code inline="">ng-show</code>)</p>
</li>
</ul>
</blockquote>
<p><strong>Solution:</strong></p>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div ng-app="taskApp" ng-controller="taskCtrl"&gt;
  &lt;h3&gt;Checklist&lt;/h3&gt;
  &lt;input ng-model="newTask" placeholder="New Task"&gt;
  &lt;button ng-click="addTask()" ng-disabled="!newTask"&gt;Add Task&lt;/button&gt;
  &lt;ul&gt;
    &lt;li ng-repeat="task in tasks"&gt;{{ task }}&lt;/li&gt;
  &lt;/ul&gt;
  &lt;p ng-show="tasks.length &gt; 3"&gt;Great job! You're on fire!&lt;/p&gt;
&lt;/div&gt;
&lt;script&gt;
  angular.module('taskApp', [])
    .controller('taskCtrl', function($scope) {
      $scope.tasks = ["Design logo", "Setup database"];
      $scope.addTask = function() {
        if ($scope.newTask) {
          $scope.tasks.push($scope.newTask);
          $scope.newTask = "";
        }
      }
    });
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h2><strong>Looking Ahead</strong></h2>
<p><strong>Mike:</strong><br>
“These directives save us tons of code. What about creating our own directive someday?”</p>
<p><strong>Sara:</strong><br>
“There’s a whole world of custom directives—we should explore that next!”</p>
<hr>
<p><strong>Try these examples in the <a href="https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_directives">W3Schools AngularJS TryIt Editor</a>.</strong></p>
<hr>
<p><strong>Ready for controllers, services, or custom directives next? Want everything so far in a single Markdown or Word doc? Just say the word!</strong></p></body></html>Absolutely! Here’s a **realistic, story-driven tutorial chapter** about AngularJS Directives, inspired by [[W3Schools AngularJS Directives](https://www.w3schools.com/angular/angular_directives.asp)](https://www.w3schools.com/angular/angular_directives.asp), with the StartApp team learning as they build. This will help beginners “see” why and how to use directives in their own projects.

---

# **AngularJS Directives: Giving HTML Superpowers**

## **The StartApp Team Unlocks the Secrets of Directives**

---

### **Scene: Team Brainstorming – How Can HTML Do More?**

After a busy week, the StartApp team (Sara, Mike, and Lina) wants to add new features: hide and show alerts, create dynamic lists, and build smart forms. They notice lots of mysterious `ng-` attributes in AngularJS examples.

**Sara:**
“I keep seeing `ng-model`, `ng-repeat`, `ng-show` in code. What are these for?”

**Mike (reading):**
“These are called AngularJS **directives**. They give normal HTML elements new abilities—sort of like HTML with superpowers!”

**Lina:**
“Cool! So, we can use these to build smarter UIs with less code?”

---

## **What is an AngularJS Directive?**

* **Directives** are special attributes (they usually start with `ng-`) that tell AngularJS to do something special with a DOM element.
* They extend HTML with custom behavior.

---

## **The Team Tries Out Common Directives**

### **1. `ng-app` – Bootstrapping AngularJS**

They already use `ng-app` to declare the AngularJS application:

```html
<div ng-app="taskApp">
  <!-- AngularJS is active here -->
</div>
```

---

### **2. `ng-init` – Initialize Data**

Sara wants to pre-fill some data for quick demos:

```html
<div ng-app ng-init="greeting='Hi there!'; score=42">
  <p>{{ greeting }}</p>
  <p>Score: {{ score }}</p>
</div>
```

---

### **3. `ng-model` – Two-way Binding with Forms**

They revisit their live greeting feature:

```html
<input ng-model="userName" placeholder="Type your name">
<p>Hello, {{ userName }}!</p>
```

**Result:** The page updates as soon as the user types.

---

### **4. `ng-repeat` – Listing Data**

Mike wants to show the team’s top tasks:

```html
<div ng-app ng-init="tasks=['Design','Develop','Deploy']">
  <ul>
    <li ng-repeat="t in tasks">{{ t }}</li>
  </ul>
</div>
```

**Result:** A list displays all three tasks automatically.

---

### **5. `ng-show` and `ng-hide` – Showing and Hiding Elements**

Lina needs to show a warning only if the user leaves the name blank:

```html
<input ng-model="userName" placeholder="Type your name">
<p ng-show="!userName">Please enter your name above.</p>
```

**Result:** The warning is only visible if the input is empty.

---

### **6. `ng-disabled` – Dynamically Disable Buttons**

Sara wants to disable the “Add Task” button until the input isn’t empty:

```html
<input ng-model="newTask" placeholder="New Task">
<button ng-disabled="!newTask">Add Task</button>
```

**Result:** The button is only enabled when `newTask` has a value.

---

## **Team Discussion: Why Are Directives Useful?**

* **Mike:** “Directives make our HTML cleaner and smarter. We write less JS, and focus on the UI.”
* **Sara:** “I can build forms and lists without manual DOM updates or event listeners.”
* **Lina:** “It’s easy to prototype! I can show or hide parts of the UI just with attributes.”

---

## **Recap Table: Most Useful AngularJS Directives**

| Directive     | Purpose                                     | Example                                       |
| ------------- | ------------------------------------------- | --------------------------------------------- |
| `ng-app`      | Defines the AngularJS application           | `<div ng-app="myApp">`                        |
| `ng-init`     | Initializes variables                       | `<div ng-init="x=10">`                        |
| `ng-model`    | Two-way binds input to a variable           | `<input ng-model="name">`                     |
| `ng-repeat`   | Repeats an element for each item in array   | `<li ng-repeat="i in items">{{ i }}</li>`     |
| `ng-show`     | Shows element if expression is true         | `<p ng-show="isVisible">Hello</p>`            |
| `ng-hide`     | Hides element if expression is true         | `<p ng-hide="isHidden">Hello</p>`             |
| `ng-disabled` | Disables input/button if expression is true | `<button ng-disabled="!inputVal">Go</button>` |

---

## **Quick Team Challenge: Practice with Directives**

> Can you build a checklist that:
>
> * Shows a list of tasks (`ng-repeat`)
> * Lets the user type a new task (`ng-model`)
> * Disables the “Add” button if the input is empty (`ng-disabled`)
> * Shows a congratulatory message if the list has more than 3 tasks (`ng-show`)

**Solution:**

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
</head>
<body>
<div ng-app="taskApp" ng-controller="taskCtrl">
  <h3>Checklist</h3>
  <input ng-model="newTask" placeholder="New Task">
  <button ng-click="addTask()" ng-disabled="!newTask">Add Task</button>
  <ul>
    <li ng-repeat="task in tasks">{{ task }}</li>
  </ul>
  <p ng-show="tasks.length > 3">Great job! You're on fire!</p>
</div>
<script>
  angular.module('taskApp', [])
    .controller('taskCtrl', function($scope) {
      $scope.tasks = ["Design logo", "Setup database"];
      $scope.addTask = function() {
        if ($scope.newTask) {
          $scope.tasks.push($scope.newTask);
          $scope.newTask = "";
        }
      }
    });
</script>
</body>
</html>
```

---

## **Looking Ahead**

**Mike:**
“These directives save us tons of code. What about creating our own directive someday?”

**Sara:**
“There’s a whole world of custom directives—we should explore that next!”

---

**Try these examples in the [[W3Schools AngularJS TryIt Editor](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_directives)](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_directives).**