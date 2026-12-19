# Ex.06 Design of a Standard Calculator
## Date:
12/12/26
## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
calc.html
```
<html>
<head>
    <title>Calculator</title>
    <link rel="stylesheet" href="calc.css">
</head>
<body>

    <h2 align="center">
        ELAKKYA SRI(26005879)
    </h2>
    <div class="cal">
    <input type="text" id="result" disabled>
    <br><Br>
    <div class="num">
    <div class="b1">
    <button onclick="display('1')">1</button>
    <button onclick="display('2')">2</button>
    <button onclick="display('3')">3</button>
    <button onclick="display('+')">+</button>
    </div>
    <br><br>
    <div class="b2">
    <button onclick="display('4')">4</button>
    <button onclick="display('5')">5</button>
    <button onclick="display('6')">6</button>
    <button onclick="display('-')">-</button>
    </div>
    <br><br>
    <div class="b3">
    <button onclick="display('7')">7</button>
    <button onclick="display('8')">8</button>
    <button onclick="display('9')">9</button>
    <button onclick="display('*')">*</button>
    </div>
    <br><br>
    <div class="b4">
    <button onclick="display('0')">0</button>
    <button onclick="display('/')">/</button>
    <button onclick="calculate()">=</button>
    <button onclick="clearScreen()">C</button>
    </div>
    </div>
    <script src="cal.js"></script>
    </div>
</body>
</html>
```
calc.css
```
#result {
    width: 250px;
    height: 40px;
    text-align: right;
    font-size: 20px;
}

.cal {
    margin-left: 40%;
    margin-top: 150px;
    background-color: #26765b;
    height: 300px;
    width: 250px;
    padding: 10px;
}

.num {
    background-color: rgba(26, 37, 37, 0.466);
    padding: 20px;
}

.b1,.b2,.b3,.b4 {
    display: flex;
    gap: 37px;
}

button {
    background-color: rgb(240, 179, 139);
    border-style: solid;
    border-radius: 10px;
    border-color: rgba(153, 255, 189, 0.179);
}

h2 {
    color: beige;
    margin-top:40px;
    margin-right:38px;
}

body {
    background-color: black;
}
```
cal.js
```
function display(value) {
    document.getElementById("result").value += value;
}

function calculate() {
    let x = document.getElementById("result").value;
    document.getElementById("result").value = eval(x);
}

function clearScreen() {
    document.getElementById("result").value = "";
}
```
## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
