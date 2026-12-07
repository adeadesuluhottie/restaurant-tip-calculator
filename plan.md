CAPSTONE

1. The request

A friend asked me to create a tip calculator that lets a user enter one restaurant bill and compare three tip options: 15%, 18%, and 20%.

2. Questions & with answers

What information does the user enter? (The bill amount.)

Which tip percentages should be available? (15%, 18%, and 20%.)

What should the calculator show? (The tip amount and total bill for each percentage.)

How should money be shown? (With a dollar sign and two decimal places, like $55.00. If I can.)

What happens if the user enters an invalid input (blank, negative number, letters)? (Display error messages.)

3. Inputs

One restaurant bill amount (numbers entered by the user and converted to a number).

Three (numbers/amounts) with the tip percentages (15, 18, and 20).


4. Steps

Input the bill amount.

Check whether the amount entered is valid.

Show an error message if the amount is not valid.

Calculate the tip amount for each percentage.

Add the tip amount to the original bill/input.

Format the amounts to two decimal places.(If possible.)

Show the three results (tip percentage, tip amount, and total bill).

5. Outputs

A tip percentage. A Tip amount. And a total bill (tip included).

A 15% tip is $8.25. And the total is $63.25


6. Test cases

Input      |  Expected result          | Why

$55 at 15% |  Tip: $8.25 Total: $63.25 | Confirms the 15% calculation.

$55 at 18% |  Tip: $9.90 Total: $64.90 | Confirms the 18% calculation.

$55 at 20% |  Tip: $11.00 Total:$66.   | Confirms the 20% calculation.

hello      |   Only numbers please.    | Letters are not accepted as a bill amount.



7. Pseudocode

GET the restaurant bill amount
MAKE an list with 15%, 18%, and 20%

IF the input is blank:
DISPLAY an error message

IF the input is negative:
DISPLAY an error message

IF the input are letters:
DISPLAY an error message


FOR EACH tip option:

CALCULATE the tip amount
ADD the tip amount to the bill
DISPLAY the percentage, tip amount, and total, with a dollar sign and two decimal places.
