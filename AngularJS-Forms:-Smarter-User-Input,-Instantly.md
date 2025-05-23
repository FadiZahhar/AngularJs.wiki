<h2><strong>The StartApp Team Builds Real-World Forms</strong></h2>
<hr>
<h3><strong>Scene: Ready for Real Users</strong></h3>
<p>The client comes back with a classic feature request:</p>
<blockquote>
<p>“Please make a real registration form! It should show a live preview as users fill it out, and let’s display some validation messages to help them get it right.”</p>
</blockquote>
<p><strong>Lina (Designer):</strong><br>
“We want it to look good, update instantly, and guide users as they type.”</p>
<p><strong>Sara (Junior Dev):</strong><br>
“That’s what AngularJS forms are perfect for! With <code inline="">ng-model</code>, we get live updates, and Angular even helps us track validity.”</p>
<hr>
<h2><strong>1. Building a Basic AngularJS Form</strong></h2>
<p><strong>Sara starts simple:</strong></p>
<pre><code class="language-html">&lt;form ng-app="formApp" ng-controller="formCtrl"&gt;
  &lt;p&gt;Name: &lt;input ng-model="user.name"&gt;&lt;/p&gt;
  &lt;p&gt;Email: &lt;input ng-model="user.email"&gt;&lt;/p&gt;
  &lt;p&gt;Password: &lt;input type="password" ng-model="user.password"&gt;&lt;/p&gt;
&lt;/form&gt;
&lt;h4&gt;Live Preview:&lt;/h4&gt;
&lt;p&gt;Name: {{ user.name }}&lt;/p&gt;
&lt;p&gt;Email: {{ user.email }}&lt;/p&gt;
</code></pre>
<ul>
<li>
<p>Everything the user types appears instantly in the preview—thanks to <code inline="">ng-model</code>.</p>
</li>
</ul>
<hr>
<h2><strong>2. Adding Validation with AngularJS</strong></h2>
<p><strong>Mike (Team Lead):</strong><br>
“How do we help users avoid mistakes before submitting?”</p>
<p><strong>AngularJS tracks form and input state using special properties:</strong></p>
<pre><code class="language-html">&lt;form name="regForm"&gt;
  &lt;p&gt;
    Name: &lt;input name="name" ng-model="user.name" required&gt;
    &lt;span ng-show="regForm.name.$touched &amp;&amp; regForm.name.$invalid"&gt;Required!&lt;/span&gt;
  &lt;/p&gt;
  &lt;p&gt;
    Email: &lt;input name="email" ng-model="user.email" required&gt;
    &lt;span ng-show="regForm.email.$touched &amp;&amp; regForm.email.$invalid"&gt;Required!&lt;/span&gt;
  &lt;/p&gt;
  &lt;p&gt;
    Password: &lt;input type="password" name="password" ng-model="user.password" ng-minlength="6" required&gt;
    &lt;span ng-show="regForm.password.$touched &amp;&amp; regForm.password.$invalid"&gt;
      Must be at least 6 characters!
    &lt;/span&gt;
  &lt;/p&gt;
  &lt;button ng-disabled="regForm.$invalid"&gt;Submit&lt;/button&gt;
&lt;/form&gt;
</code></pre>
<ul>
<li>
<p><code inline="">ng-show</code> only displays messages when a field is touched and invalid.</p>
</li>
<li>
<p>The Submit button is disabled unless the form is valid.</p>
</li>
</ul>
<hr>
<h2><strong>3. Advanced: Showing Form States</strong></h2>
<p><strong>Sara:</strong><br>
“AngularJS forms have useful properties for every field and the whole form:”</p>

Property | What it Means
-- | --
$valid / $invalid | Is input/form valid?
$touched / $untouched | Has the user focused out?
$dirty / $pristine | Has the field changed?


<p><strong>Example:</strong></p>
<pre><code class="language-html">&lt;p ng-show="regForm.name.$dirty &amp;&amp; regForm.name.$valid"&gt;Thanks for your name!&lt;/p&gt;
</code></pre>
<hr>
<h2><strong>4. Full Example: Registration with Validation and Live Preview</strong></h2>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div ng-app="formApp" ng-controller="formCtrl"&gt;
  &lt;form name="regForm"&gt;
    &lt;p&gt;
      Name: &lt;input name="name" ng-model="user.name" required&gt;
      &lt;span ng-show="regForm.name.$touched &amp;&amp; regForm.name.$invalid"&gt;Required!&lt;/span&gt;
    &lt;/p&gt;
    &lt;p&gt;
      Email: &lt;input name="email" ng-model="user.email" required&gt;
      &lt;span ng-show="regForm.email.$touched &amp;&amp; regForm.email.$invalid"&gt;Required!&lt;/span&gt;
    &lt;/p&gt;
    &lt;p&gt;
      Password: &lt;input type="password" name="password" ng-model="user.password" ng-minlength="6" required&gt;
      &lt;span ng-show="regForm.password.$touched &amp;&amp; regForm.password.$invalid"&gt;Must be at least 6 characters!&lt;/span&gt;
    &lt;/p&gt;
    &lt;button ng-disabled="regForm.$invalid"&gt;Submit&lt;/button&gt;
  &lt;/form&gt;
  &lt;h4&gt;Live Preview:&lt;/h4&gt;
  &lt;p&gt;Name: {{ user.name }}&lt;/p&gt;
  &lt;p&gt;Email: {{ user.email }}&lt;/p&gt;
&lt;/div&gt;
&lt;script&gt;
angular.module('formApp', []).controller('formCtrl', function($scope) {
  $scope.user = {};
});
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h2><strong>5. Team Discussion: Why Use AngularJS Forms?</strong></h2>
<ul>
<li>
<p><strong>Sara:</strong> “We get real-time updates, validation, and error messages—all with hardly any code.”</p>
</li>
<li>
<p><strong>Lina:</strong> “It’s easy to keep the user on track and prevent mistakes.”</p>
</li>
<li>
<p><strong>Mike:</strong> “Cleaner code, fewer bugs, and a better experience for everyone!”</p>
</li>
</ul>
<hr>
<h2><strong>Quick Team Challenge: Add a Confirm Password Field</strong></h2>
<blockquote>
<p>Can you add a “Confirm Password” input that shows a message if it doesn’t match the first password?</p>
</blockquote>
<p><strong>Hint:</strong> Use <code inline="">ng-model="user.confirm"</code> and compare <code inline="">user.password</code> to <code inline="">user.confirm</code>.</p>
<hr>
<h2><strong>Key Takeaways</strong></h2>
<ul>
<li>
<p><strong>AngularJS forms are dynamic, interactive, and user-friendly.</strong></p>
</li>
<li>
<p>Use <code inline="">ng-model</code> for live data, validation directives (<code inline="">required</code>, <code inline="">ng-minlength</code>), and form state properties for instant feedback.</p>
</li>
<li>
<p>AngularJS disables submission until everything is valid—making safe, modern forms easy!</p>
</li>
</ul>
<hr>
<h3><strong>Team Conclusion</strong></h3>
<p><strong>Lina:</strong><br>
“Our forms look great, guide users, and prevent bad input. Let’s move on to form submission and maybe even routing next!”</p>
<hr>
<p><strong>Try these examples live in the <a href="https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_forms">W3Schools AngularJS TryIt Editor</a>.</strong></p>
<hr>
<p><strong>Want the next chapter, or a single file with all chapters so far? Just let me know!</strong></p></body></html>Absolutely! Here’s a **real-world, story-driven chapter** about AngularJS Forms, inspired by [[W3Schools AngularJS Forms](https://www.w3schools.com/angular/angular_forms.asp)](https://www.w3schools.com/angular/angular_forms.asp), featuring the StartApp team as they make their app’s forms smarter, more interactive, and ready for real users.

---

# **AngularJS Forms: Smarter User Input, Instantly**

## **The StartApp Team Builds Real-World Forms**

---

### **Scene: Ready for Real Users**

The client comes back with a classic feature request:

> “Please make a real registration form! It should show a live preview as users fill it out, and let’s display some validation messages to help them get it right.”

**Lina (Designer):**
“We want it to look good, update instantly, and guide users as they type.”

**Sara (Junior Dev):**
“That’s what AngularJS forms are perfect for! With `ng-model`, we get live updates, and Angular even helps us track validity.”

---

## **1. Building a Basic AngularJS Form**

**Sara starts simple:**

```html
<form ng-app="formApp" ng-controller="formCtrl">
  <p>Name: <input ng-model="user.name"></p>
  <p>Email: <input ng-model="user.email"></p>
  <p>Password: <input type="password" ng-model="user.password"></p>
</form>
<h4>Live Preview:</h4>
<p>Name: {{ user.name }}</p>
<p>Email: {{ user.email }}</p>
```

* Everything the user types appears instantly in the preview—thanks to `ng-model`.

---

## **2. Adding Validation with AngularJS**

**Mike (Team Lead):**
“How do we help users avoid mistakes before submitting?”

**AngularJS tracks form and input state using special properties:**

```html
<form name="regForm">
  <p>
    Name: <input name="name" ng-model="user.name" required>
    <span ng-show="regForm.name.$touched && regForm.name.$invalid">Required!</span>
  </p>
  <p>
    Email: <input name="email" ng-model="user.email" required>
    <span ng-show="regForm.email.$touched && regForm.email.$invalid">Required!</span>
  </p>
  <p>
    Password: <input type="password" name="password" ng-model="user.password" ng-minlength="6" required>
    <span ng-show="regForm.password.$touched && regForm.password.$invalid">
      Must be at least 6 characters!
    </span>
  </p>
  <button ng-disabled="regForm.$invalid">Submit</button>
</form>
```

* `ng-show` only displays messages when a field is touched and invalid.
* The Submit button is disabled unless the form is valid.

---

## **3. Advanced: Showing Form States**

**Sara:**
“AngularJS forms have useful properties for every field and the whole form:”

| Property                  | What it Means             |
| ------------------------- | ------------------------- |
| `$valid` / `$invalid`     | Is input/form valid?      |
| `$touched` / `$untouched` | Has the user focused out? |
| `$dirty` / `$pristine`    | Has the field changed?    |

**Example:**

```html
<p ng-show="regForm.name.$dirty && regForm.name.$valid">Thanks for your name!</p>
```

---

## **4. Full Example: Registration with Validation and Live Preview**

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
</head>
<body>
<div ng-app="formApp" ng-controller="formCtrl">
  <form name="regForm">
    <p>
      Name: <input name="name" ng-model="user.name" required>
      <span ng-show="regForm.name.$touched && regForm.name.$invalid">Required!</span>
    </p>
    <p>
      Email: <input name="email" ng-model="user.email" required>
      <span ng-show="regForm.email.$touched && regForm.email.$invalid">Required!</span>
    </p>
    <p>
      Password: <input type="password" name="password" ng-model="user.password" ng-minlength="6" required>
      <span ng-show="regForm.password.$touched && regForm.password.$invalid">Must be at least 6 characters!</span>
    </p>
    <button ng-disabled="regForm.$invalid">Submit</button>
  </form>
  <h4>Live Preview:</h4>
  <p>Name: {{ user.name }}</p>
  <p>Email: {{ user.email }}</p>
</div>
<script>
angular.module('formApp', []).controller('formCtrl', function($scope) {
  $scope.user = {};
});
</script>
</body>
</html>
```

---

## **5. Team Discussion: Why Use AngularJS Forms?**

* **Sara:** “We get real-time updates, validation, and error messages—all with hardly any code.”
* **Lina:** “It’s easy to keep the user on track and prevent mistakes.”
* **Mike:** “Cleaner code, fewer bugs, and a better experience for everyone!”

---

## **Quick Team Challenge: Add a Confirm Password Field**

> Can you add a “Confirm Password” input that shows a message if it doesn’t match the first password?

**Hint:** Use `ng-model="user.confirm"` and compare `user.password` to `user.confirm`.

---

## **Key Takeaways**

* **AngularJS forms are dynamic, interactive, and user-friendly.**
* Use `ng-model` for live data, validation directives (`required`, `ng-minlength`), and form state properties for instant feedback.
* AngularJS disables submission until everything is valid—making safe, modern forms easy!

---

### **Team Conclusion**

**Lina:**
“Our forms look great, guide users, and prevent bad input. Let’s move on to form submission and maybe even routing next!”

---

**Try these examples live in the [[W3Schools AngularJS TryIt Editor](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_forms)](https://www.w3schools.com/angular/angular_tryit.asp?filename=tryangular_forms).**