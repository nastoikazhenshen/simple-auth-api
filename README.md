# Simple Auth API

## Project Overview

This project is a simple authentication service that demonstrates how a login feature is implemented in a web application. It follows a typical client–server architecture where user credentials are processed by a web server and validated against stored data.

The project was developed as part of an assignment focused on understanding system interactions and documenting backend logic.

---

## Architecture

The application consists of three main components:

* **Client (User)** – sends authentication data (username and password)
* **Web Server** – processes incoming requests and handles business logic
* **Database** – stores user data and returns it when requested

The interaction between these components follows a standard request–response model.

---

## Project Structure

The project is organized into logical parts that separate responsibilities:

* **Server entry point** – initializes the application and starts the server
* **Routes** – define available endpoints and map them to handlers
* **Controllers** – contain the main logic for handling requests
* **Services (optional)** – implement business logic such as validation
* **Database layer** – responsible for storing and retrieving user data
* **Configuration files** – store environment variables and settings

This structure helps keep the code modular and easier to maintain.

---

## Authentication Flow

The login process follows these steps:

1. The user provides a username and password
2. The request is sent to the server
3. The server retrieves user data from the database
4. The credentials are validated
5. The server returns a response indicating success or failure

This flow is represented in the sequence diagram included in the project.

---

## Sequence Diagram

The sequence diagram illustrates how the user, server, and database interact during the login process. It shows the order of operations and how data flows between components.

---

## Purpose

The main purpose of this project is to:

* demonstrate how authentication works in a web application
* show interaction between system components over time
* provide a clear and structured backend implementation

---

## How to Run

Install dependencies and start the server:

```bash
npm install
npm start
```

---

## Notes

This is a simplified implementation intended for educational purposes. It can be extended with additional features such as secure password storage, token-based authentication, and improved error handling.
