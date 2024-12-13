# Welcome to the PocketTracker GitHub Wiki! This wiki serves as comprehensive documentation for the PocketTracker project, which helps users track their expenses efficiently while providing a user-friendly interface. Below, you'll find an overview of the project's purpose, features, architecture, and setup instructions.

## Overview
PocketTracker is a web application that allows users to:

* Sign up and manage their accounts.
* Add, edit, delete, and view expenses.
* Categorize expenses and sort them by price or time.
* Enhance user experience with aesthetic UI elements and intuitive navigation.
## Technology Stack
* Frontend: React, React-Router, React-Bootstrap, Axios
* Backend: Node.js, Express.js
* Database: MongoDB (using Mongoose ODM)
## Features
### 1. User Authentication
* Users can sign up with a unique username and password.
* Usernames are validated to avoid duplication during sign-up.
### 2. Expense Management
Users can:
* Add expenses with descriptions, amounts, categories, and timestamps.
* View a list of all expenses.
* Edit or delete individual expenses.
* Sort expenses by price or time.
### 3. Aesthetic UI
The application uses React-Bootstrap components for a modern design.
Custom styling ensures a visually pleasing experience, including:
* Purple-themed buttons and navigation bars (#663ce2).
* Category-based icons for each expense.
* Background image integration for the home page.
### 4. Sort and Filter
Expenses can be sorted:
* By price (ascending).
* By time (newest or oldest).
## Code Structure
The project follows a modular structure:

Frontend Components
### Home

Displays a welcoming message and a sign-up button.
Background image in the lower half.
### SignUp

Handles user sign-up with validations and form styling.
### AddExpense

Allows users to add new expenses using a form.
Includes category selection and validations.
### EditExpense

Lets users modify existing expenses.
### ViewExpenses

Displays a list of all expenses, allowing deletion and sorting.
### ExpensesList

Maps over the list of expenses and renders ExpenseItem.
### ExpenseItem

Displays individual expense details, including a category-specific icon.
### Backend Routes:

/api/users (POST, GET, PUT, DELETE)
Handles user creation, retrieval, updates, and deletion.
/api/expenses (POST, GET, PUT, DELETE)
Manages expenses and supports filtering by ID.
### Models:

User Model: Validates and stores user credentials.
Expense Model: Defines the schema for expense details.
Setup Instructions
Prerequisites
Node.js and npm installed.
MongoDB setup (either locally or via MongoDB Atlas).
Git installed.