This calculator can perform basic arithmetic operations like addition, subtraction, multiplication and division.
We have used tkinter Module to make this calculator.
So firstly we import the module and create a window Of our calculator.
Then we select the geometry, choose the title and the minimum size of our window.
Now, we use the entry component to create a text box.

click(num) function:
    It stores the text of the entry box in variable "result", if any.
    Then delete the text in the entry box.
    And insert the Concatenated text of "result" and "click(num)".

numeric buttons
    The window has been provided with all the digits.
    The width and height of each button has been placed using the place method.
    The "click" function has been applied on all the digits.

operator Function
    When any operator is Clicked, The text of the entry box is saved in "n1".
    A variable "math" has been used to assign the name of the each Operator function that will be used in the "equal" function.
    As the "click" function converted the first number to string so we used variable "i" to convert the number into integer and store it.
    After we click any operator the number from the text box gets hidden.

Operator buttons
    Buttons has been created addition subtraction multiplication and division.
    Their positions has been set using the "place" method.
    Each button has been provided with separate function definitions which only differs in the value of the "math" variable.


So we write the first number into the entry box.
After clicking any operator the number gets hidden and saved in the variable "result".
The second number is then typed.

Equal function
    As soon as the equal button is clicked, The second numbered is saved in n2.
    Now the "math" variable comes into action,
    Then, the if elif blocks has been used for each specific operation after checking the "math" variable.
    The arithmetic operation is carried and the result is printed in the entry box.

Clear button
    The clear button has been used to any text in the entry box.

The main loop has been used so that the function runs as long as we want.