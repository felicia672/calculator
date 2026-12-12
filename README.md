# Ex.No:06 JavaScript Calculator
## Date:
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vintage Gold Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="background-flower flower-one">✿</div>
    <div class="background-flower flower-two">❀</div>
    <div class="background-flower flower-three">✿</div>

    <main class="calculator">

        <div class="top-decoration">✧ ❀ ✧</div>

        <h1>Golden Bloom</h1>
        <p class="subtitle">A little vintage magic</p>

        <div class="display">
            <div id="previous"></div>
            <input type="text" id="screen"
                   placeholder="0" readonly>
        </div>

        <div class="buttons">

            <button class="special" onclick="clearScreen()">C</button>
            <button class="special" onclick="deleteNumber()">DEL</button>
            <button class="operator" onclick="appendOperator('%')">%</button>
            <button class="operator" onclick="appendOperator('/')">÷</button>

            <button onclick="appendNumber('7')">7</button>
            <button onclick="appendNumber('8')">8</button>
            <button onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="appendOperator('*')">×</button>

            <button onclick="appendNumber('4')">4</button>
            <button onclick="appendNumber('5')">5</button>
            <button onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="appendOperator('-')">−</button>

            <button onclick="appendNumber('1')">1</button>
            <button onclick="appendNumber('2')">2</button>
            <button onclick="appendNumber('3')">3</button>
            <button class="operator" onclick="appendOperator('+')">+</button>

            <button class="zero" onclick="appendNumber('0')">0</button>
            <button onclick="appendNumber('.')">.</button>
            <button class="equals" onclick="calculate()">=</button>

        </div>

        <div class="bottom-decoration">❀ Made with elegance ❀</div>

    </main>

    <script src="script.js"></script>
</body>
</html>
```


## OUTPUT
<img width="1896" height="907" alt="Screenshot 2026-12-12 153729" src="https://github.com/user-attachments/assets/63986318-976b-4167-9bad-85bbda955c89" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
