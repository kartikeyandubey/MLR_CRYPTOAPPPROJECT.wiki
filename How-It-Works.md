### How Vertex Exchange Works

Overview

Vertex Exchange is a platform-independent crypto exchange application that lets users convert their cryptocurrency into USDT or Indian Rupees (INR). The system is built from three connected parts: a frontend the user interacts with, a backend that processes requests and conversion logic, and a database that stores application data. Together they take a user from “I have crypto” to “I have USDT or INR” in a few clear steps.

Step 1: The user opens the app

Because Vertex Exchange is platform independent, users can reach it from different devices and operating systems without needing a separate version for each. The frontend greets them with a simple interface where they can start a conversion straight away, without wading through unnecessary menus or screens.

Step 2: Choosing the crypto and the amount

The user selects the cryptocurrency they want to convert and enters the amount. The frontend checks the input right away, for example catching empty fields or invalid amounts, so mistakes are flagged before anything is sent for processing.

Step 3: Choosing the target, USDT or INR

Next, the user picks what they want to receive. Choosing USDT converts their crypto into a stablecoin, which helps them hold value without constant price swings. Choosing INR converts their crypto into Indian Rupees. This is the core of the app: one place, two clear outcomes.

Step 4: The backend calculates the conversion

Once the user submits their choice, the frontend sends the request to the backend. The backend is the logic layer of the system. It receives the selected crypto, amount and target currency, works out the conversion value, and prepares a summary of the result. This keeps the calculation logic in one place instead of scattered across the interface.

Step 5: Review and confirm

The conversion details are sent back to the frontend and shown to the user in a clear summary. The user reviews everything before committing. Nothing is finalised until they confirm, which keeps the process transparent and gives them control.

Step 6: Processing and recording the transaction

When the user confirms, the backend processes the conversion and records the transaction in the database. The database stores the information the application needs to function, such as transaction records and related data, in an organised and consistent way. This also makes it possible to look back at past activity and keeps the system reliable as it grows.

Step 7: Completion

After the conversion is processed, the backend sends a confirmation to the frontend, and the user sees that their conversion is complete.

Why the three-layer design matters

Separating the project into frontend, backend and database gives it several advantages:

Clarity: each layer has one job, which makes the system easier to understand and explain.
Maintainability: a change to the interface doesn’t require rewriting the conversion logic, and vice versa.
Scalability: each layer can be improved or expanded independently as the project grows.
Teamwork: different team members can work on different layers at the same time.

Platform independence

The app isn’t tied to a single operating system or device, so users can access the same service whichever platform they prefer. This keeps the experience consistent and makes the project more accessible.

Summary

In short, a user selects a crypto and an amount, chooses USDT or INR, reviews the result, and confirms. Behind the scenes, the frontend collects and validates the input, the backend calculates and processes the conversion, and the database records everything. The result is a simple, organised flow that makes converting crypto feel straightforward.

Vertex Exchange is an academic project. Cryptocurrency values can change quickly and carry risk. Nothing here is financial advice.