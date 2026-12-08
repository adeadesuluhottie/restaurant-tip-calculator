# Restaurant Tip Calculator

A tool that helps users calculate and compare three restaurant tip options based on one bill amount.

## The problem

Calculating tips by manually can be inconvenient, right?  Well there is a solution to that. This calculator allows users to compare different tip percentages and see how much their total bill would be.

## How to run it

You need nothing installed.

1. Open the [live page](https://adeadesuluhottie.github.io/restaurant-tip-calculator/)
2. Enter your restaurant bill amount and click "Calculate Tips" to compare the tip amounts and totals for 15%, 18%, and 20%.

Or click "Code", then "Download ZIP", unzip the folder, and open `index.html` in your browser.

## What it looks like when it works

```

15% tip: $8.25 | Total: $63.25
18% tip: $9.90 | Total: $64.90
20% tip: $11.00 | Total: $66.00

```

## How I built it

- Written in JavaScript, HTML and CSS, first as a pen on CodePen, then kept here on GitHub.
- The tip percentages are preset, and the bill amount is entered by the user.
- I decided to display the results in a list instead of a table because I don't know how to create a table.
- AI use: My Code Coach helped me with tip calculations, input validation, formatting amounts to two decimal places, and adjusting the layout for smaller screens.

## What I would change next

- Add an option for users to enter a custom tip percentage.
- Allow users to split the total bill between multiple people.

## Files

- `index.html`: the page, which loads `style.css` and `script.js`
- `style.css`: styles the colors, fonts, buttons, spacing, and layout.
- `script.js`: holds the tip percentages, validates user input, calculates tips, and displays the results.
- `plan.md`: my capstone plan from the course.
