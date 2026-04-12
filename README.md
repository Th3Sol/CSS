# CSS

# Quick Links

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

# Caesar Cipher

## Quick Links
- [a. Working of Caesar Cipher with Example](#a-working-of-caesar-cipher-with-example)
- [b. Compare Caesar Cipher with Columnar Transposition Cipher](#b-compare-caesar-cipher-with-columnar-transposition-cipher)
- [c. C Program](#c-c-program-to-implement-caesar-cipher-technique-to-perform-encryption-and-decryption-of-text)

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

### Question

**How is Python script embedded in HTML?**

### Answer

Python script is embedded in HTML using the **PyScript framework**.

* PyScript allows running Python directly in the browser.
* Uses `<py-script>` tag to write Python code.
* External Python files can be included using `<py-config>` or `<py-script src="">`.
* Python runtime runs using **WebAssembly** in the browser.
* Requires internet connection to load PyScript libraries.

Example:

```html
<py-script>
print("Hello")
</py-script>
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

### Question

**How do you convert JSON into JavaScript object?**

### Answer

JSON (JavaScript Object Notation) is converted into a JavaScript object using **JSON.parse()**.

* Takes JSON string as input.
* Converts it into JavaScript object.
* Properties can be accessed using **dot notation**.

Example:

```javascript
let obj = JSON.parse('{"name":"John"}');
```

To convert **object → JSON**, use:

```javascript
JSON.stringify()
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

### Question

**What is interpolation in data binding?**

### Answer

Interpolation is a technique used in **AngularJS** to display dynamic data in HTML.

* Uses **double curly braces `{{ }}`**
* Binds expressions from model to view
* Automatically updates UI when data changes
* Used to display variables or expressions

Example:

```html
<h1>{{name}}</h1>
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

### Question

**Differentiate one-way and two-way data binding**

### Answer

| One-way Binding             | Two-way Binding               |
| --------------------------- | ----------------------------- |
| Data flows in one direction | Data flows in both directions |
| Model → View                | Model ↔ View                  |
| Model changes update UI     | UI changes update model       |
| Faster and simpler          | More powerful                 |
| Used mostly in React        | Used in AngularJS             |

Example:

One-way

```
{{name}}
```

Two-way

```
ng-model="name"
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

### Question

**Can we apply multiple filters? How?**

### Answer

Yes, multiple filters can be applied in **AngularJS**.

* Filters use the **pipe `|` symbol**.
* Multiple filters can be chained together.
* Each filter processes the output of the previous filter.

Example:

```
{{ name | uppercase | limitTo:5 }}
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

### Question

**How to apply filter to directive?**

### Answer

Filters are applied in **AngularJS directives** using `|`.

Example:

```
<p>{{ amount | currency }}</p>
```

Inside directive:

```
<li ng-repeat="x in names | uppercase">{{x}}</li>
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

### Question

**Does AngularJS override original events?**

### Answer

No, AngularJS **does not override original HTML events**.

* It extends functionality using directives like **ng-click**.
* Original DOM events still exist.
* AngularJS integrates events with its **data binding system**.

Example:

```
<button ng-click="fun()">Click</button>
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

### Question

**What are contextual variables in AngularJS?**

### Answer

AngularJS provides special variables in **ng-repeat loops**.

* `$index` → position of element
* `$first` → true if first element
* `$last` → true if last element
* `$even` → true if even index
* `$odd` → true if odd index

Used to control UI behavior dynamically.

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

### Question

**What is the role of `$scope` in controller?**

### Answer

`$scope` connects the **controller and view**.

* Acts as a bridge between HTML and JavaScript.
* Stores data and functions.
* Enables data binding.
* Changes in `$scope` automatically update the UI.

Example:

```
$scope.name = "John";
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

### Question

**Differentiate Internal vs External Controller**

### Answer

| Internal Controller     | External Controller         |
| ----------------------- | --------------------------- |
| Defined inside HTML     | Defined in separate JS file |
| Suitable for small apps | Better for large apps       |
| Less reusable           | More reusable               |
| Less organized          | Well structured             |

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

### Question

**Difference between CSS Stylesheet and CSS Modules**

### Answer

| CSS Stylesheet           | CSS Modules           |
| ------------------------ | --------------------- |
| Global scope             | Local scope           |
| Class names may conflict | Unique class names    |
| Traditional method       | Used in modern React  |
| Applies globally         | Applies per component |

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

### Question

**What is the purpose of `useState()` in React?**

### Answer

`useState()` is a **React Hook** used to manage state in functional components.

* Allows state management without class components.
* Returns two values:

  * current state value
  * function to update state
* When state changes, the component **re-renders**.

Example:

```
const [name, setName] = useState("");
```

* `name` → state value
* `setName()` → updates state

---

---

## a. Working of Caesar Cipher with Example

Definition:
Caesar Cipher is a substitution cipher where each letter in the plaintext is shifted by a fixed number of positions in the alphabet.

Formula:

Encryption:
C = (P + K) mod 26

Decryption:
P = (C - K) mod 26

Where:
P = Plaintext letter position  
C = Ciphertext letter position  
K = Key (shift value)

Example:

Plaintext = HELLO  
Key = 3  

Shift each letter by 3:
H → K  
E → H  
L → O  
L → O  
O → R  

Ciphertext = KHOOR  

Decryption: Shift back by 3
K → H  
H → E  
O → L  
O → L  
R → O  

Original Text = HELLO

---

## b. Compare Caesar Cipher with Columnar Transposition Cipher

Basis | Caesar Cipher | Columnar Transposition Cipher
------|--------------|-------------------------------
Type | Substitution Cipher | Transposition Cipher
Working | Replaces letters by shifted letters | Rearranges positions of letters
Key | Number shift | Keyword / Column order
Security | Very weak | Stronger than Caesar
Frequency Analysis | Easy to break | Harder to break
Speed | Fast and simple | Slower than Caesar
Implementation | Easy | Moderate
Weakness | Only 25 possible keys | Can still be broken with analysis

---

Strength and Weakness

Caesar Cipher

Strength:
Very simple to use  
Fast encryption/decryption  
Good for learning basics  

Weakness:
Easy brute-force attack  
Weak security  
Predictable pattern  

Columnar Transposition Cipher

Strength:
Better security than Caesar  
Hides letter positions  
Harder to guess  

Weakness:
More complex process  
Slower than Caesar  
Can be broken with enough ciphertext  

---

## c. C Program to implement Caesar cipher technique to perform encryption and decryption of text

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <conio.h>

int main() {
    char text[100], result[100], decrypted[100];
    int key, i;

    printf("Enter text: ");
    fgets(text, sizeof(text), stdin);

    text[strcspn(text, "\n")] = '\0';

    printf("Enter key: ");
    scanf("%d", &key);

    // Encryption
    for(i = 0; text[i] != '\0'; i++) {
        char ch = text[i];

        if(isupper(ch))
            result[i] = ((ch - 'A' + key) % 26) + 'A';
        else if(islower(ch))
            result[i] = ((ch - 'a' + key) % 26) + 'a';
        else
            result[i] = ch;
    }
    result[i] = '\0';

    printf("\nEncrypted Text: %s", result);

    // Decryption
    for(i = 0; result[i] != '\0'; i++) {
        char ch = result[i];

        if(isupper(ch))
            decrypted[i] = ((ch - 'A' - key + 26) % 26) + 'A';
        else if(islower(ch))
            decrypted[i] = ((ch - 'a' - key + 26) % 26) + 'a';
        else
            decrypted[i] = ch;
    }
    decrypted[i] = '\0';

    printf("\nDecrypted Text: %s", decrypted);

    getch();
    return 0;
}
```
