# DAY2-OF-FASTAPI

## What is an API?

An **API (Application Programming Interface)** is a set of rules and endpoints that allows two software applications to communicate and exchange data with each other.
In web development, a client (such as a website or mobile app) sends an HTTP request (`GET`, `POST`, `PUT`, `DELETE`) to an API endpoint, and the server responds with structured data—most commonly in **JSON** format.

## Why Use an API?

- **Separation of Frontend and Backend**: Teams can build and update the user interface and server logic independently.
- **Reusability**: A single backend API can power a web app, mobile app, and third-party integrations at the same time.
- **Security & Control**: Centralizes authentication, data validation, and access rules instead of exposing the database directly.
- **Automation & Integration**: Makes it easy to connect different services (payments, maps, AI models, databases).

## Why Use FastAPI?

- **Very Fast Performance**: Built on Starlette and Pydantic, offering performance comparable to Node.js and Go.
- **Automatic Validation**: Uses standard Python type hints to validate incoming requests and serialize responses automatically.
- **Interactive Docs Out of the Box**: Automatically creates Swagger UI (`/docs`) and ReDoc (`/redoc`) for testing endpoints immediately.
- **Modern & Async-Ready**: Supports `async`/`await` natively for handling concurrent requests cleanly with minimal boilerplate.
