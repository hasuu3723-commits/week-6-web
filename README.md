
# SpendWise – Interactive Budget Dashboard

## Project Description

SpendWise is an interactive budgeting application that helps users manage their monthly budgets, track expenses, and monitor their remaining balance.

## Improvements Made This Week

- Added JavaScript decision-making using conditional statements.
- Used arrays to store multiple expense records.
- Added loops to calculate and display expenses.
- Added DOM manipulation to update dashboard information.
- Added event listeners to handle user interactions.
- Added a dynamic financial report.
- Added budget warnings when expenses reach or exceed the budget.
- Added input validation.
- Improved the responsive dashboard design.

## 1. How Conditionals Are Used

Conditional statements help the application make decisions based on the user's financial information.

Examples:

- If the budget is zero, the application asks the user to enter a valid budget.
- If expenses exceed the budget, a warning is displayed.
- If the user spends 80% or more of the budget, a caution message appears.
- Otherwise, the application displays a positive budget message.

## 2. How Arrays Are Used

Arrays store multiple expense records.

Each record contains a category and an amount.

Example:

```javascript
let expenses = [
    { category: "Food", amount: 300 },
    { category: "Transport", amount: 100 },
    { category: "Rent", amount: 600 }
];
```

This makes it easier to manage and update multiple expenses.

## 3. How Loops Are Used

A for loop processes expense records.

The application uses loops to:

- Calculate total expenses.
- Display expense categories.
- Process user-entered expense information.

## 4. How the DOM Is Updated

DOM manipulation allows JavaScript to change webpage content dynamically.

The application uses:

- `getElementById()` to select HTML elements.
- `textContent` to update dashboard information.
- `innerHTML` to display financial reports.
- `createElement()` to create expense records.
- `appendChild()` to add expense records to the webpage.

## 5. How User Interactions Are Handled

The application uses an event listener to detect form submission.

When the user clicks the Update Dashboard button:

1. JavaScript collects the entered values.
2. It validates the information.
3. It updates the expense array.
4. It calculates the total expenses.
5. It updates the dashboard and financial report.
6. It displays a success or warning message.

## 6. Challenges and Solutions

**Challenge 1:** Calculating multiple expenses.

**Solution:** Used arrays and for loops to process expense records.

**Challenge 2:** Updating the dashboard automatically.

**Solution:** Used DOM manipulation to display updated information.

**Challenge 3:** Handling incorrect user input.

**Solution:** Added conditional statements and input validation.

**Challenge 4:** Showing different budget situations.

**Solution:** Used if, else if, and else statements to display appropriate messages.

## Technologies Used

- HTML5
- CSS3
- JavaScript

## How to Run the Project

1. Download or clone the project.
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Enter your monthly budget and expenses.
5. Click Update Dashboard.

## Project Files

- `index.html`
- `style.css`
- `script.js`
- `README.md`

## Author

SpendWise Project
