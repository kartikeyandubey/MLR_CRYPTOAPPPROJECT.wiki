┌─────────────────────────────┐
│          USER               │
│  (any device / platform)    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         FRONTEND            │
│  Interface and input        │
│  validation                 │
└──────────────┬──────────────┘
               │  request / response
               ▼
┌─────────────────────────────┐
│          BACKEND            │
│  Conversion logic and       │
│  transaction processing     │
└──────────────┬──────────────┘
               │  read / write
               ▼
┌─────────────────────────────┐
│         DATABASE            │
│  Transactions and           │
│  application data           │
└─────────────────────────────┘

Layer 1: Frontend (presentation layer)

The frontend is what the user sees and interacts with. It lets users pick a cryptocurrency, enter an amount, choose USDT or INR, and review the result. It also validates input, such as empty fields or invalid amounts, before sending anything onward. Because the app is platform independent, this layer is designed to work across different devices and operating systems.

Layer 2: Backend (logic layer)

The backend is the brain of the system. It receives requests from the frontend, calculates the conversion, prepares the summary shown to the user, processes confirmed transactions, and communicates with the database. Keeping this logic in one place makes the system easier to maintain and update.

Layer 3: Database (data layer)

The database stores the information the application needs, including transaction records and related data. The backend is the only layer that talks to it, which keeps the data protected, organised and consistent.

* Data flow

The user enters a crypto, amount and target (USDT or INR) in the frontend.
The frontend validates the input and sends a request to the backend.
The backend calculates the conversion and returns a summary.
The user reviews and confirms.
The backend processes the transaction and records it in the database.
A confirmation travels back through the backend to the frontend and the user.

* Why this architecture

Separation of concerns: each layer does one job, so the system is easy to understand.
Maintainability: one layer can change without rewriting the others.
Scalability: each layer can grow independently.
Teamwork: team members can build different layers in parallel.
Security: the frontend never talks to the database directly.