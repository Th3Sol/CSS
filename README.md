# CSS
---

# 📌 Quick Links

1. [PyScript – Print List](#1-pyscript--print-list-using-for-loop)
2. [JSON Object Display](#2-json-object-display)
3. [Full Name using Properties](#3-full-name-using-properties)
4. [Input Name and Display](#4-input-name-and-display)
5. [Full Name in Capital](#5-full-name-in-capital)
6. [Currency Format](#6-currency-format)
7. [Keypress Counter](#7-keypress-counter)
8. [AngularJS Country List](#8-angularjs-country-list)
9. [Parent–Child Controller](#9-parentchild-controller)
10. [External Controller](#10-external-controller-single-file-safe)
11. [React CSS Approaches](#11-react-css-approaches)
12. [React useState Hook](#12-react-usestate-hook)

---

# 1. PyScript – Print List using for loop

```html
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="https://pyscript.net/latest/pyscript.css">
<script defer src="https://pyscript.net/latest/pyscript.js"></script>
</head>

<body>

<h3>List of Elements</h3>

<py-script>
items = ["Apple", "Banana", "Mango", "Orange"]

for i in items:
    print(i)
</py-script>

</body>
</html>
```

---

# 2. JSON Object Display

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
let person = {
  name: "John",
  age: 25,
  city: "Pune"
};

document.getElementById("demo").innerHTML =
person.name + " " + person.age + " " + person.city;
</script>

</body>
</html>
```

---

# 3. Full Name using Properties

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
let person = {
  firstName: "John",
  lastName: "Doe"
};

document.getElementById("demo").innerHTML =
person.firstName + " " + person.lastName;
</script>

</body>
</html>
```

---

# 4. Input Name and Display

```html
<!DOCTYPE html>
<html>
<body>

<input type="text" id="name" placeholder="Enter Name">
<button onclick="show()">Submit</button>

<p id="output"></p>

<script>
function show() {
  let name = document.getElementById("name").value;
  document.getElementById("output").innerHTML = name;
}
</script>

</body>
</html>
```

---

# 5. Full Name in Capital

```html
<!DOCTYPE html>
<html>
<body>

First Name: <input type="text" id="fname"><br><br>
Last Name: <input type="text" id="lname"><br><br>

<button onclick="show()">Show</button>

<p id="demo"></p>

<script>
function show() {
  let f = document.getElementById("fname").value;
  let l = document.getElementById("lname").value;

  document.getElementById("demo").innerHTML =
  (f + " " + l).toUpperCase();
}
</script>

</body>
</html>
```

---

# 6. Currency Format

```html
<!DOCTYPE html>
<html>
<body>

<input type="number" id="amt">
<button onclick="show()">Convert</button>

<p id="demo"></p>

<script>
function show() {
  let amt = document.getElementById("amt").value;

  document.getElementById("demo").innerHTML =
  new Intl.NumberFormat('en-IN', {
    style: 'currency',
    currency: 'INR'
  }).format(amt);
}
</script>

</body>
</html>
```

---

# 7. Keypress Counter

```html
<!DOCTYPE html>
<html>
<body>

<input type="text" onkeypress="countKey()">
<p>Key Count: <span id="count">0</span></p>

<script>
let c = 0;

function countKey() {
  c++;
  document.getElementById("count").innerHTML = c;
}
</script>

</body>
</html>
```

---

# 8. AngularJS Country List

```html
<!DOCTYPE html>
<html ng-app="">
<head>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>

<body>

<ul>
  <li ng-repeat="country in ['India','USA','UK','Japan']">
    {{country}}
  </li>
</ul>

</body>
</html>
```

---

# 9. Parent–Child Controller

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>

<body>

<div ng-controller="parentCtrl">
  <h2>Parent: {{message}}</h2>

  <div ng-controller="childCtrl">
    <h3>Child: {{message}}</h3>
  </div>
</div>

<script>
var app = angular.module("myApp", []);

app.controller("parentCtrl", function($scope) {
  $scope.message = "Hello from Parent";
});

app.controller("childCtrl", function($scope) {
  $scope.message = "Hello from Child";
});
</script>

</body>
</html>
```

---

# 10. External Controller (Single File Safe)

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>

<body ng-controller="myCtrl">

<h2>{{msg}}</h2>

<script>
var app = angular.module("myApp", []);

app.controller("myCtrl", function($scope) {
  $scope.msg = "Hello from External Controller";
});
</script>

</body>
</html>
```

---

# 11. React CSS Approaches

```javascript
import React from "react";

function App() {
  const inlineStyle = { color: "red" };

  return (
    <div>
      <h1 style={inlineStyle}>Inline CSS</h1>
      <h1 className="external">Stylesheet CSS</h1>
      <h1 className="module">CSS Module</h1>
    </div>
  );
}

export default App;
```

---

# 12. React useState Hook

```javascript
import React, { useState } from "react";

function App() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        onChange={(e) => setName(e.target.value)}
      />
      <h2>{name}</h2>
    </div>
  );
}

export default App;
```

---
