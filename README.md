🏛️ Indian States REST API (Express.js)

A simple REST API built using Node.js and Express.js to manage data of Indian states such as population, literacy rate, annual budget, and GDP.

🚀 Features

Get all states

Get state by ID

Get state with highest GDP

Add new state

Update full state details

Update specific fields (GDP, literacy, population, budget)

Delete by ID

Delete by name

Delete states below a literacy threshold

🛠️ Tech Stack

Node.js

Express.js

CORS

REST API Architecture

📦 Installation

Clone the repository:

git clone https://github.com/your-username/your-repo-name.git

Navigate into the project folder:

cd your-repo-name

Install dependencies:

npm install

Start the server:

node index.js

Server will run on:

http://localhost:3000
📌 API Endpoints
🏠 Home
GET /

Response:

Server running on port 3000
📄 Get All States
GET /states
📈 Get State With Highest GDP
GET /states/highest-gdp
🔍 Get State By ID
GET /states/:id

Example:

GET /states/1
➕ Add New State
POST /states

Request Body (JSON):

{
  "name": "New State",
  "population": 5000000,
  "literacyRate": 75.5,
  "annualBudget": 120000,
  "gdp": 9000000
}
🔄 Replace Entire State (PUT)
PUT /states/:id
💰 Update Budget
PUT /states/:id/budget

Request Body:

{
  "annualBudget": 200000
}
👥 Update Population
PUT /states/:id/population
📚 Update Literacy Rate
PATCH /states/:id/literacy
📊 Update GDP
PATCH /states/:id/gdp
✏️ Partial Update
PATCH /states/:id

You can send any fields you want to update.

❌ Delete State By ID
DELETE /states/:id
❌ Delete State By Name
DELETE /states/name/:name
🧹 Delete States Below Literacy Rate
DELETE /states/low-literacy/:value

Example:

DELETE /states/low-literacy/70
📊 Sample State Data

Each state object contains:

{
  "id": 1,
  "name": "Andhra Pradesh",
  "population": 49386799,
  "literacyRate": 67.02,
  "annualBudget": 279279,
  "gdp": 14000000
}
📂 Project Structure
project-folder/
│
├── index.js
├── package.json
└── README.md
