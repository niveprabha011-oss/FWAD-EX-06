EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
<!DOCTYPE html> 

<html lang="en"> 

<head> 

    <meta charset="UTF-8"> 

    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 

    <title>My Calculator</title> 

    <link rel="stylesheet" href="style.css"> 

</head> 

<body> 

 

    <div class="calculator"> 

        <h2>Calculator</h2> 

 

        <div class="display"> 

            <div id="previous"></div> 

            <input type="text" id="result" value="0" readonly> 

        </div> 

 

        <div class="buttons"> 

            <button class="clear" onclick="clearDisplay()">C</button> 

            <button class="delete" onclick="deleteLast()">DEL</button> 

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

 

            <button onclick="appendNumber('0')">0</button> 

            <button onclick="appendDecimal()">.</button> 

            <button class="equal" onclick="calculate()">=</button> 

        </div> 

    </div> 

 

    <script src="script.js"></script> 

</body> 

</html>
OUTPUT:


<img width="612" height="797" alt="image" src="https://github.com/user-attachments/assets/accbd8d7-a64b-4cd9-ae84-8fc9c36e2909" />

<img width="548" height="752" alt="image" src="https://github.com/user-attachments/assets/81d7dc46-4f30-4388-8084-27ab25115c1d" />

RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
