# Ex.06 Design of a Standard Calculator
## Date:11.11.2026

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Standard Calculator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #eef2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .calculator {
            background-color: #1e272e;
            padding: 25px;
            border-radius: 16px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.25);
            width: 320px;
        }

        .calculator h2 {
            color: #d2dae2;
            text-align: center;
            font-size: 18px;
            margin-bottom: 15px;
            letter-spacing: 1px;
        }

        #display {
            width: 100%;
            height: 60px;
            background-color: #2f3640;
            color: #ffffff;
            border: none;
            border-radius: 8px;
            text-align: right;
            padding: 0 15px;
            font-size: 28px;
            margin-bottom: 18px;
            outline: none;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        button {
            height: 52px;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            background-color: #485460;
            color: #ffffff;
            transition: background-color 0.2s, transform 0.1s;
        }

        button:hover {
            background-color: #576574;
        }

        button:active {
            transform: scale(0.96);
        }

        .operator {
            background-color: #ff9f43;
            color: #1e272e;
        }

        .operator:hover {
            background-color: #feca57;
        }

        .clear {
            background-color: #ee5253;
        }

        .clear:hover {
            background-color: #ff6b6b;
        }

        .equal {
            background-color: #1dd1a1;
            color: #1e272e;
            grid-column: span 2;
        }

        .equal:hover {
            background-color: #10ac84;
        }
    </style>
</head>
<body>

    <div class="calculator">
        <h2>STANDARD CALCULATOR</h2>
        <input type="text" id="display" readonly placeholder="0">
        
        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="clear" onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="appendValue('%')">%</button>
            <button class="operator" onclick="appendValue('/')">/</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="operator" onclick="appendValue('*')">*</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="operator" onclick="appendValue('-')">-</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button class="operator" onclick="appendValue('+')">+</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>

    <script>
        const display = document.getElementById("display");

        function appendValue(val) {
            display.value += val;
        }

        function clearDisplay() {
            display.value = "";
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                if (display.value === "") return;
                // Evaluates +, -, *, /, and % operations
                let result = eval(display.value);
                display.value = Number.isFinite(result) ? result : "Error";
            } catch (error) {
                display.value = "Error";
            }
        }
    </script>

</body>
</html>
```

## OUTPUT:
<img width="1344" height="756" alt="image_f635a0c6 (1)" src="https://github.com/user-attachments/assets/7f00b30a-f170-4ad5-9ce2-60b0deb865b1" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
