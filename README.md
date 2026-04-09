Expense Tracker

## Features

* Add income and expense transactions
* Edit and delete transactions
* View current balance
* Track total income and total expenses
* Categorize expenses
* Transaction history
* Responsive and clean UI
* Real-time balance updates
* Data stored securely in database/local storage

---

## Tech Stack

### Frontend

* React.js
* HTML5
* CSS3
* JavaScript
* Axios
* React Router DOM

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Other Tools

* Chart.js / Recharts
* LocalStorage / REST API
* Git & GitHub

---

## Screenshots

Add your screenshots inside a `screenshots` folder.

Example:

screenshots/dashboard.png
screenshots/add-expense.png
screenshots/history.png

Then include them in README:

![Dashboard](screenshots/dashboard.png)
![Add Expense](screenshots/add-expense.png)
![Transaction History](screenshots/history.png)

---

## Folder Structure

Expense-Tracker/
│
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── context/
│   ├── services/
│   ├── App.js
│   └── index.js
│
├── server/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   └── server.js
│
├── package.json
├── README.md
└── .env

---

## Installation & Setup

### 1. Clone the Repository

git clone https://github.com/your-username/expense-tracker.git

### 2. Move to the Project Folder

cd expense-tracker

### 3. Install Dependencies

npm install

If your project has a backend folder:

cd server
npm install

---

## Environment Variables

Create a `.env` file if needed:

PORT=5000
MONGO_URL=your_mongodb_connection_string

---

## Run the Application

### Frontend

npm start

### Backend

cd server
npm start

Application will run on:

Frontend: http://localhost:3000
Backend: http://localhost:5000

---

## How It Works

1. User adds income or expense transactions.
2. The application updates the total balance automatically.
3. Transactions are stored and displayed in history.
4. Users can filter or categorize expenses.
5. Charts/graphs show spending patterns.

---

## Main Functionalities

### Add Transaction

Allows users to add an income or expense amount with description and category.

### Balance Summary

Shows:

* Current Balance
* Total Income
* Total Expense

### Transaction History

Displays all previous transactions with date and category.

### Charts and Analytics

Visual representation of spending and income trends.

---

## Learning Outcomes

This project helped me learn:

* React state management
* CRUD operations
* API integration
* Database handling
* Building reusable components
* Financial data visualization
* Full-stack application development
