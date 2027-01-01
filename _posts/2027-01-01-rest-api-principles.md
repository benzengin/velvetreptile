---
title: "REST API Principles: From Fundamentals to Production with Node.js and Express.js"
date: 2027-01-01 08:00:00 +0100
categories: [Software Engineering, Backend Development]
tags: [rest-api, nodejs, expressjs, http, api-design, javascript, backend, security, testing, devops]
description: "A comprehensive hands-on guide to REST API principles, architecture, implementation, security, testing, and production operations using Node.js and Express.js."
---
{% raw %}
# REST API Principles: From Fundamentals to Production with Node.js and Express.js

## Table of Contents

- [1. Introduction to APIs and REST](#1-introduction-to-apis-and-rest)
  - [1.1 What Is an API?](#11-what-is-an-api)
  - [1.2 Understanding REST Architecture](#12-understanding-rest-architecture)
  - [1.3 REST vs Other API Architectures](#13-rest-vs-other-api-architectures)
- [2. Understanding HTTP Fundamentals](#2-understanding-http-fundamentals)
  - [2.1 HTTP Requests and Responses](#21-http-requests-and-responses)
  - [2.2 HTTP Methods and Their Responsibilities](#22-http-methods-and-their-responsibilities)
  - [2.3 HTTP Status Codes](#23-http-status-codes)
- [3. REST Resource Design and URL Structure](#3-rest-resource-design-and-url-structure)
  - [3.1 Designing Resources and Endpoints](#31-designing-resources-and-endpoints)
  - [3.2 Naming Conventions and API Versioning](#32-naming-conventions-and-api-versioning)
  - [3.3 Filtering, Sorting, and Pagination](#33-filtering-sorting-and-pagination)
- [4. JSON, Headers, and Data Exchange](#4-json-headers-and-data-exchange)
  - [4.1 Working with JSON](#41-working-with-json)
  - [4.2 HTTP Headers and Content Negotiation](#42-http-headers-and-content-negotiation)
  - [4.3 Request Validation and Data Integrity](#43-request-validation-and-data-integrity)
- [5. Building Your First REST API with Express.js](#5-building-your-first-rest-api-with-expressjs)
  - [5.1 Preparing the Development Environment](#51-preparing-the-development-environment)
  - [5.2 Creating Routes and Controllers](#52-creating-routes-and-controllers)
  - [5.3 Implementing CRUD Operations](#53-implementing-crud-operations)
- [6. REST API Architecture and Code Organization](#6-rest-api-architecture-and-code-organization)
  - [6.1 Separation of Concerns](#61-separation-of-concerns)
  - [6.2 Middleware and Request Processing](#62-middleware-and-request-processing)
  - [6.3 Centralized Error Handling](#63-centralized-error-handling)
- [7. Database Integration and Persistence](#7-database-integration-and-persistence)
  - [7.1 Connecting an API to a Database](#71-connecting-an-api-to-a-database)
  - [7.2 Data Models and Relationships](#72-data-models-and-relationships)
  - [7.3 Transactions and Data Consistency](#73-transactions-and-data-consistency)
- [8. REST API Security](#8-rest-api-security)
  - [8.1 Authentication and Authorization](#81-authentication-and-authorization)
  - [8.2 Protecting API Endpoints](#82-protecting-api-endpoints)
  - [8.3 Common API Security Threats](#83-common-api-security-threats)
- [9. API Testing and Documentation](#9-api-testing-and-documentation)
  - [9.1 Testing REST Endpoints](#91-testing-rest-endpoints)
  - [9.2 Automated Integration and Contract Testing](#92-automated-integration-and-contract-testing)
  - [9.3 Documenting APIs with OpenAPI](#93-documenting-apis-with-openapi)
- [10. Performance, Reliability, and Scalability](#10-performance-reliability-and-scalability)
  - [10.1 API Performance Optimization](#101-api-performance-optimization)
  - [10.2 Reliability, Timeouts, and Rate Limiting](#102-reliability-timeouts-and-rate-limiting)
  - [10.3 Scaling REST APIs](#103-scaling-rest-apis)
- [11. Deploying and Operating REST APIs](#11-deploying-and-operating-rest-apis)
  - [11.1 Containerizing the Application](#111-containerizing-the-application)
  - [11.2 CI/CD and Deployment Automation](#112-cicd-and-deployment-automation)
  - [11.3 Monitoring, Logging, and Troubleshooting](#113-monitoring-logging-and-troubleshooting)
- [12. Advanced REST API Design](#12-advanced-rest-api-design)
  - [12.1 Idempotency and Safe Operations](#121-idempotency-and-safe-operations)
  - [12.2 Caching and Conditional Requests](#122-caching-and-conditional-requests)
  - [12.3 Webhooks and Asynchronous Processing](#123-webhooks-and-asynchronous-processing)
- [13. Hands-On Project: Build an Express.js Movie API](#13-hands-on-project-build-an-expressjs-movie-api)
  - [13.1 Define the Project Architecture](#131-define-the-project-architecture)
  - [13.2 Implement the API Endpoints](#132-implement-the-api-endpoints)
  - [13.3 Add Validation, Security, and Testing](#133-add-validation-security-and-testing)
  - [13.4 Containerize and Deploy the Application](#134-containerize-and-deploy-the-application)
- [14. Real-World REST API Scenarios](#14-real-world-rest-api-scenarios)
  - [14.1 E-Commerce Product and Order API](#141-e-commerce-product-and-order-api)
  - [14.2 User Management and Identity API](#142-user-management-and-identity-api)
  - [14.3 Microservices Communication API](#143-microservices-communication-api)
  - [14.4 Payment Processing API](#144-payment-processing-api)
  - [14.5 File Upload and Media API](#145-file-upload-and-media-api)
- [15. Troubleshooting and Best Practices](#15-troubleshooting-and-best-practices)
  - [15.1 Diagnosing Common API Failures](#151-diagnosing-common-api-failures)
  - [15.2 Designing Maintainable APIs](#152-designing-maintainable-apis)
  - [15.3 Production Readiness Checklist](#153-production-readiness-checklist)
- [16. REST API Interview Preparation: 100 Questions and Answers](#16-rest-api-interview-preparation-100-questions-and-answers)
  - [16.1 REST Fundamentals: Questions 1–20](#161-rest-fundamentals-questions-120)
  - [16.2 HTTP and API Design: Questions 21–40](#162-http-and-api-design-questions-2140)
  - [16.3 Express.js and Implementation: Questions 41–60](#163-expressjs-and-implementation-questions-4160)
  - [16.4 Security and Testing: Questions 61–80](#164-security-and-testing-questions-6180)
  - [16.5 Production and Advanced Concepts: Questions 81–100](#165-production-and-advanced-concepts-questions-81100)
- [17. Final Learning Path and Practical Exercises](#17-final-learning-path-and-practical-exercises)
  - [17.1 Recommended Learning Sequence](#171-recommended-learning-sequence)
  - [17.2 Practical Exercises](#172-practical-exercises)
  - [17.3 Final Knowledge Assessment](#173-final-knowledge-assessment)

---

## 1. Introduction to APIs and REST

Modern applications rarely operate in isolation. A mobile application communicates with a backend, a frontend retrieves information from services, and microservices exchange data across distributed environments.

APIs make these interactions possible.

REST is one of the most widely adopted architectural approaches for designing HTTP-based APIs. Understanding its principles helps developers build interfaces that are predictable, scalable, and maintainable.

### 1.1 What Is an API?

An Application Programming Interface (API) defines how software components communicate.

Instead of allowing one application to access another application's internal implementation, an API exposes a controlled interface.

For example, a movie application does not need direct access to a database. It sends an HTTP request to an API, which processes the request and returns the required information.

**Why this matters:**

- Applications can communicate without sharing internal implementation details.
- Frontend and backend teams can develop independently.
- Services can be reused by different clients.
- Security and access control can be managed centrally.

#### Example: Understanding an API Interaction

Imagine a mobile application displaying a list of movies.

Step 1: The user opens the application.

Step 2: The frontend sends a request:

```http
GET /api/v1/movies HTTP/1.1
Host: api.example.com
Accept: application/json
```

Step 3: The backend receives the request and retrieves movie information.

Step 4: The API returns a JSON response:

```json
{
  "data": [
    {
      "id": 1,
      "title": "Inception",
      "year": 2010
    },
    {
      "id": 2,
      "title": "Interstellar",
      "year": 2014
    }
  ]
}
```

Step 5: The frontend processes the response and displays the movies.

The frontend does not need to understand how the database works. It only needs to understand the API contract.

### 1.2 Understanding REST Architecture

REST stands for Representational State Transfer.

It is an architectural style introduced by Roy Fielding. REST defines constraints for designing distributed systems rather than prescribing a specific programming language or framework.

The main REST constraints are:

- **Client-server:** Separate user interfaces from backend responsibilities.
- **Statelessness:** Each request contains the information necessary to process it.
- **Cacheability:** Responses should indicate whether they can be cached.
- **Uniform interface:** Resources are accessed through consistent interfaces.
- **Layered system:** Clients do not need to know whether they communicate directly with the application or through intermediate components.
- **Code on demand:** An optional constraint that allows servers to provide executable code to clients.

A practical REST API commonly uses HTTP, resource-oriented URLs, standard HTTP methods, and representations such as JSON.

**Why this matters:**

- Stateless services are easier to scale horizontally.
- Standard interfaces simplify integrations.
- Cacheable responses can reduce unnecessary backend work.
- Clear resource boundaries make APIs easier to maintain.

#### Example: Applying REST Principles

Consider a movie management API.

Step 1: Define the resource:

```text
Movie
```

Step 2: Identify its collection endpoint:

```text
/api/v1/movies
```

Step 3: Define individual resource access:

```text
/api/v1/movies/42
```

Step 4: Use HTTP methods to express operations:

```http
GET /api/v1/movies/42
PUT /api/v1/movies/42
DELETE /api/v1/movies/42
```

Step 5: Ensure requests are stateless. Authentication information and necessary parameters must accompany each request rather than depending on hidden server-side session state.

The result is a consistent interface that different clients can consume.

### 1.3 REST vs Other API Architectures

REST is not the only approach to application communication.

Other common technologies include GraphQL, gRPC, and SOAP.

| Technology | Main characteristic | Typical use case |
|---|---|---|
| REST | Resource-oriented HTTP interface | Web and mobile backends |
| GraphQL | Clients request specific data fields | Complex frontend data requirements |
| gRPC | High-performance RPC using Protocol Buffers | Internal service communication |
| SOAP | Structured XML messaging protocol | Some enterprise and legacy integrations |

Choosing an API architecture depends on the application's requirements, integration environment, performance expectations, and operational complexity.

**Why this matters:**

- REST is often a practical choice for public-facing APIs.
- GraphQL can help when clients need flexible data selection.
- gRPC is useful for strongly defined service-to-service communication.
- Existing enterprise systems may require SOAP compatibility.

#### Example: Choosing an API Architecture

A company operates three systems:

1. A public online shopping application.
2. An internal inventory microservice.
3. A legacy enterprise integration platform.

A possible design:

Step 1: Use REST for the public shopping API because it offers broad compatibility.

Step 2: Evaluate gRPC for internal service communication where strongly typed contracts and efficient communication are valuable.

Step 3: Retain SOAP integration for the legacy platform if its interface cannot be changed.

Step 4: Document the responsibilities and contracts of each interface.

The goal is not to select one technology for everything. It is to select an appropriate communication model for each requirement.

---

## 2. Understanding HTTP Fundamentals

HTTP is the communication protocol commonly used by REST APIs.

Understanding its request-response model is essential before implementing endpoints.

### 2.1 HTTP Requests and Responses

An HTTP request contains information describing what a client wants to do.

An HTTP response communicates the result.

A typical request contains:

- HTTP method.
- Request path.
- Headers.
- Optional body.

A response contains:

- Status code.
- Headers.
- Optional body.

**Why this matters:**

- Helps identify where communication failures occur.
- Makes debugging with tools such as curl easier.
- Provides a foundation for API security and performance analysis.

#### Example: Inspecting an HTTP Exchange

Step 1: Send a request:

```bash
curl -i https://api.example.com/api/v1/movies/42
```

Step 2: Inspect the response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache
```

Step 3: Examine the response body:

```json
{
  "id": 42,
  "title": "Interstellar",
  "year": 2014
}
```

Step 4: If the API returns an error, inspect the status code and response body.

Step 5: Use the request path, method, and headers to determine whether the client sent the correct information.

### 2.2 HTTP Methods and Their Responsibilities

HTTP methods describe the intended operation.

| Method | Purpose | Typical behavior |
|---|---|---|
| GET | Retrieve a resource | Safe and idempotent |
| POST | Create a resource or trigger processing | Usually not idempotent |
| PUT | Replace a resource | Idempotent |
| PATCH | Partially modify a resource | Not guaranteed to be idempotent |
| DELETE | Remove a resource | Idempotent by HTTP semantics |
| HEAD | Retrieve headers without the response body | Safe and idempotent |
| OPTIONS | Discover communication options | Safe and idempotent |

A method's semantics should be respected when designing endpoints.

**Why this matters:**

- Clients can understand the expected behavior.
- Caching and retry mechanisms work more predictably.
- APIs become easier to integrate with standard HTTP tooling.

#### Example: Implementing CRUD with HTTP Methods

Imagine managing movies.

Step 1: Retrieve all movies:

```http
GET /api/v1/movies
```

Step 2: Retrieve one movie:

```http
GET /api/v1/movies/42
```

Step 3: Create a movie:

```http
POST /api/v1/movies
Content-Type: application/json
```

```json
{
  "title": "Dune",
  "year": 2021
}
```

Step 4: Replace an existing movie:

```http
PUT /api/v1/movies/42
```

Step 5: Partially update a movie:

```http
PATCH /api/v1/movies/42
```

```json
{
  "year": 2024
}
```

Step 6: Delete a movie:

```http
DELETE /api/v1/movies/42
```

Notice that each method communicates a specific intention.

### 2.3 HTTP Status Codes

Status codes communicate the outcome of an HTTP request.

They are grouped into five categories:

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Important API status codes include:

- `200 OK`: Request completed successfully.
- `201 Created`: A resource was created.
- `202 Accepted`: Processing was accepted but is not complete.
- `204 No Content`: Request succeeded without a response body.
- `400 Bad Request`: Invalid request.
- `401 Unauthorized`: Authentication is missing or invalid.
- `403 Forbidden`: Authenticated client lacks permission.
- `404 Not Found`: Resource does not exist or is not accessible.
- `409 Conflict`: Request conflicts with the current resource state.
- `422 Unprocessable Content`: Request content cannot be processed semantically.
- `429 Too Many Requests`: Rate limit exceeded.
- `500 Internal Server Error`: Unexpected server failure.
- `503 Service Unavailable`: Service temporarily unavailable.

**Why this matters:**

- Clients can respond appropriately to failures.
- Monitoring systems can classify application problems.
- Developers can distinguish validation errors from infrastructure failures.

#### Example: Choosing the Correct Status Code

A user attempts to create a movie without providing its title.

Step 1: The client sends a POST request.

Step 2: The API validates the request.

Step 3: The API detects that the required title is missing.

Step 4: Return a validation response:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Movie title is required."
  }
}
```

Step 5: The frontend displays the error and asks the user to correct the input.

A missing resource should normally produce `404`, not `500`. Reserve server errors for unexpected failures.

---

## 3. REST Resource Design and URL Structure

Good API design starts with understanding the resources an application manages.

A resource can represent a user, movie, order, product, or payment.

### 3.1 Designing Resources and Endpoints

REST APIs generally use nouns to represent resources.

Prefer:

```text
/api/v1/movies
/api/v1/users
/api/v1/orders
```

Avoid designing endpoints around actions when standard HTTP methods can express the operation.

For example:

```text
POST /api/v1/createMovie
```

is generally less consistent than:

```text
POST /api/v1/movies
```

Relationships can be represented through nested resources where appropriate.

```text
/api/v1/users/10/orders
```

However, avoid unnecessarily deep URL structures.

**Why this matters:**

- Consistent endpoints reduce integration complexity.
- Resource-oriented URLs communicate application structure.
- Stable resource boundaries support future expansion.

#### Example: Designing a Movie API

Step 1: Identify the main resources:

```text
Movies
Users
Reviews
```

Step 2: Define collection endpoints:

```text
GET /api/v1/movies
GET /api/v1/users
GET /api/v1/reviews
```

Step 3: Define individual resources:

```text
GET /api/v1/movies/10
GET /api/v1/users/25
```

Step 4: Define related resources:

```text
GET /api/v1/movies/10/reviews
```

Step 5: Document which operations each resource supports.

This produces an API structure that can grow without becoming difficult to understand.

### 3.2 Naming Conventions and API Versioning

API naming conventions should remain consistent.

Recommended practices include:

- Use plural resource names.
- Prefer lowercase paths.
- Use hyphens when separating words.
- Avoid exposing database table names unnecessarily.
- Keep resource identifiers stable.
- Introduce versioning when a breaking contract change is required.

A common versioning strategy uses URL prefixes:

```text
/api/v1/movies
/api/v2/movies
```

Not every change requires a new version. Adding optional response fields is often backward-compatible, while changing existing field meanings may not be.

**Why this matters:**

- Clients can migrate gradually.
- API changes become easier to coordinate.
- Teams can maintain compatibility during application upgrades.

#### Example: Introducing API Version 2

A company operates a mobile application using API version 1.

Step 1: Identify a breaking change. For example, the old API returns a single `name` field, while the new model separates `firstName` and `lastName`.

Step 2: Introduce a new endpoint:

```text
/api/v2/users
```

Step 3: Keep version 1 operational while existing clients migrate.

Step 4: Update documentation and integration tests.

Step 5: Monitor version 1 usage.

Step 6: Retire version 1 only after an agreed deprecation period and communication with consumers.

### 3.3 Filtering, Sorting, and Pagination

Returning every database record in one response is rarely a good idea.

Large collections can increase memory usage, response time, and network traffic.

Query parameters provide a standard way to control result sets.

Example:

```http
GET /api/v1/movies?genre=scifi&sort=year&page=1&limit=20
```

Common query features include:

- Filtering by category or status.
- Sorting by creation date or title.
- Pagination using page and limit.
- Searching by keywords.

For large datasets, cursor-based pagination can be more reliable than offset-based pagination.

**Why this matters:**

- Reduces unnecessary data transfer.
- Improves response performance.
- Supports applications with growing datasets.

#### Example: Paginating Movie Results

Step 1: Define query parameters:

```text
page=1
limit=10
```

Step 2: Calculate the offset:

```javascript
const offset = (page - 1) * limit;
```

Step 3: Query the database using the limit and offset.

Step 4: Return metadata with the results:

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 125,
    "totalPages": 13
  }
}
```

Step 5: Validate the requested limit to prevent clients from requesting excessively large result sets.

---

## 4. JSON, Headers, and Data Exchange

REST APIs frequently exchange data using JSON.

However, JSON is only one part of the HTTP communication contract. Headers, validation, and data representation are equally important.

### 4.1 Working with JSON

JSON stands for JavaScript Object Notation.

It is a lightweight format for representing structured data.

Example:

```json
{
  "id": 42,
  "title": "Interstellar",
  "year": 2014,
  "available": true
}
```

JSON supports strings, numbers, booleans, arrays, objects, and null values.

It does not support comments or undefined values.

**Why this matters:**

- JSON is supported by most programming languages.
- It is readable and straightforward to exchange.
- Consistent structures make frontend and backend integration easier.

#### Example: Designing a Consistent JSON Response

Step 1: Define a response structure.

Step 2: Include the resource data.

Step 3: Include useful metadata when necessary.

Step 4: Use a consistent error format.

Example:

```json
{
  "data": {
    "id": 42,
    "title": "Interstellar",
    "year": 2014
  },
  "meta": {
    "requestId": "req-123"
  }
}
```

Step 5: Document the response structure so clients know which fields are available.

### 4.2 HTTP Headers and Content Negotiation

Headers provide additional information about requests and responses.

Common request headers include:

- `Accept`: Media types the client can receive.
- `Content-Type`: Format of the request body.
- `Authorization`: Authentication credentials.
- `User-Agent`: Information about the client.

Common response headers include:

- `Content-Type`: Format of the response.
- `Cache-Control`: Caching instructions.
- `ETag`: Resource representation validator.
- `Location`: Resource location, often returned after creation.
- `Retry-After`: Suggested retry interval in applicable responses.

**Why this matters:**

- Headers influence how requests are processed.
- Content negotiation supports different representations.
- Caching and security behavior depend heavily on headers.

#### Example: Creating a Resource with Correct Headers

Step 1: Send a POST request:

```bash
curl -X POST http://localhost:3000/api/v1/movies \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"title":"Dune","year":2021}'
```

Step 2: Express parses the JSON body using middleware.

Step 3: The API validates the incoming data.

Step 4: The API creates the resource.

Step 5: Return `201 Created`, ideally with a `Location` header identifying the new resource.

### 4.3 Request Validation and Data Integrity

Never assume that client-provided information is valid.

Validation should happen at the API boundary before data reaches business logic or persistence layers.

Typical validation rules include:

- Required fields.
- Correct data types.
- Maximum string lengths.
- Valid email addresses.
- Allowed enumeration values.
- Numeric boundaries.

Validation is not a replacement for database constraints. Both application-level validation and persistence-level integrity rules are important.

**Why this matters:**

- Prevents malformed data from entering the system.
- Reduces unexpected application errors.
- Protects database integrity.
- Improves the quality of API error responses.

#### Example: Validating Movie Input

Using the Zod validation library:

```javascript
const { z } = require("zod");

const movieSchema = z.object({
  title: z.string().min(1).max(200),
  year: z.number().int().min(1888).max(2100)
});
```

Step 1: Receive the request body.

Step 2: Validate it:

```javascript
const result = movieSchema.safeParse(req.body);
```

Step 3: Check the result:

```javascript
if (!result.success) {
  return res.status(400).json({
    error: {
      code: "VALIDATION_ERROR",
      message: "Invalid movie data."
    }
  });
}
```

Step 4: Use the validated data rather than trusting the original request body.

Step 5: Apply database constraints to protect the data even if another application accesses the database.

---

## 5. Building Your First REST API with Express.js

Express.js is a lightweight Node.js framework for building HTTP applications.

It provides routing and middleware mechanisms that make it suitable for implementing REST APIs.

### 5.1 Preparing the Development Environment

Before building an API, prepare a reproducible development environment.

Required components:

- Node.js.
- npm.
- A code editor.
- curl or an API testing client.
- Git.

**Why this matters:**

- Establishes a consistent development workflow.
- Makes the application easier to test.
- Creates a foundation for automated delivery.

#### Example: Creating an Express Project

Step 1: Create a project directory:

```bash
mkdir movie-api
cd movie-api
```

Step 2: Initialize npm:

```bash
npm init -y
```

Step 3: Install Express:

```bash
npm install express
```

Step 4: Create the application file:

```bash
touch server.js
```

Step 5: Add a start script to `package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  }
}
```

Step 6: Start the application:

```bash
npm run dev
```

### 5.2 Creating Routes and Controllers

Routes define which HTTP requests an application accepts.

Controllers handle the corresponding request and response logic.

For a small learning project, these responsibilities can initially exist in one file. As the application grows, separating them improves maintainability.

**Why this matters:**

- Keeps endpoint definitions understandable.
- Separates HTTP concerns from business logic.
- Makes testing individual components easier.

#### Example: Creating Your First Route

Step 1: Open `server.js`.

Step 2: Initialize Express:

```javascript
const express = require("express");

const app = express();

app.use(express.json());
```

Step 3: Define a route:

```javascript
app.get("/api/v1/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});
```

Step 4: Start the server:

```javascript
app.listen(3000, () => {
  console.log("API listening on port 3000");
});
```

Step 5: Test it:

```bash
curl http://localhost:3000/api/v1/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

### 5.3 Implementing CRUD Operations

CRUD represents Create, Read, Update, and Delete.

These operations are the foundation of many business APIs.

**Why this matters:**

- Provides a practical understanding of HTTP methods.
- Connects endpoint design to application behavior.
- Introduces the logic required for database-backed services.

#### Example: Implementing a Simple Movie Collection

For this introductory exercise, use an in-memory array.

```javascript
const express = require("express");
const app = express();

app.use(express.json());

let movies = [
  { id: 1, title: "Inception", year: 2010 },
  { id: 2, title: "Interstellar", year: 2014 }
];

let nextId = 3;

app.get("/api/v1/movies", (req, res) => {
  res.json({ data: movies });
});

app.get("/api/v1/movies/:id", (req, res) => {
  const movie = movies.find(
    item => item.id === Number(req.params.id)
  );

  if (!movie) {
    return res.status(404).json({
      error: "Movie not found"
    });
  }

  res.json({ data: movie });
});

app.post("/api/v1/movies", (req, res) => {
  const { title, year } = req.body;

  if (!title || !Number.isInteger(year)) {
    return res.status(400).json({
      error: "Valid title and year are required"
    });
  }

  const movie = {
    id: nextId++,
    title,
    year
  };

  movies.push(movie);

  res.status(201).json({ data: movie });
});

app.patch("/api/v1/movies/:id", (req, res) => {
  const movie = movies.find(
    item => item.id === Number(req.params.id)
  );

  if (!movie) {
    return res.status(404).json({
      error: "Movie not found"
    });
  }

  if (req.body.title !== undefined) {
    movie.title = req.body.title;
  }

  if (req.body.year !== undefined) {
    movie.year = req.body.year;
  }

  res.json({ data: movie });
});

app.delete("/api/v1/movies/:id", (req, res) => {
  const index = movies.findIndex(
    item => item.id === Number(req.params.id)
  );

  if (index === -1) {
    return res.status(404).json({
      error: "Movie not found"
    });
  }

  movies.splice(index, 1);

  res.status(204).send();
});

app.listen(3000, () => {
  console.log("Movie API running on port 3000");
});
```

Step 1: Start the application.

Step 2: Retrieve all movies:

```bash
curl http://localhost:3000/api/v1/movies
```

Step 3: Create a movie:

```bash
curl -X POST http://localhost:3000/api/v1/movies \
  -H "Content-Type: application/json" \
  -d '{"title":"Dune","year":2021}'
```

Step 4: Update the movie:

```bash
curl -X PATCH http://localhost:3000/api/v1/movies/3 \
  -H "Content-Type: application/json" \
  -d '{"year":2024}'
```

Step 5: Delete the movie:

```bash
curl -X DELETE http://localhost:3000/api/v1/movies/3
```

This implementation is suitable for learning, not production. Data disappears when the process restarts, and additional validation, persistence, authentication, and testing are required.

---

## 6. REST API Architecture and Code Organization

A working API is not necessarily a maintainable API.

As requirements grow, the application needs a clear internal architecture.

### 6.1 Separation of Concerns

A common backend structure separates responsibilities into layers.

- Routes define endpoints.
- Controllers process HTTP requests.
- Services implement business rules.
- Repositories handle persistence.
- Models define data structures.

This separation prevents every endpoint from becoming a mixture of routing, validation, business logic, and database operations.

**Why this matters:**

- Improves readability.
- Makes components easier to test.
- Supports independent changes.
- Reduces duplicated business logic.

#### Example: Organizing a Movie API

Step 1: Create a directory structure:

```text
movie-api/
├── src/
│   ├── routes/
│   │   └── movie.routes.js
│   ├── controllers/
│   │   └── movie.controller.js
│   ├── services/
│   │   └── movie.service.js
│   ├── repositories/
│   │   └── movie.repository.js
│   ├── middleware/
│   ├── app.js
│   └── server.js
├── tests/
├── package.json
└── Dockerfile
```

Step 2: Put endpoint definitions in the route module.

Step 3: Keep request and response handling in controllers.

Step 4: Put application rules in services.

Step 5: Keep database-specific operations in repositories.

Step 6: Test each layer independently where practical.

### 6.2 Middleware and Request Processing

Middleware functions execute during the request-response lifecycle.

They can inspect requests, authenticate users, validate input, log activity, and handle errors.

Common middleware responsibilities include:

- JSON body parsing.
- Authentication.
- Authorization.
- Request logging.
- Rate limiting.
- Security headers.
- Input validation.

**Why this matters:**

- Centralizes reusable request processing.
- Prevents duplication across endpoints.
- Makes security controls easier to apply consistently.

#### Example: Creating a Request Logging Middleware

Step 1: Define a middleware function:

```javascript
function requestLogger(req, res, next) {
  console.log({
    method: req.method,
    path: req.originalUrl,
    timestamp: new Date().toISOString()
  });

  next();
}
```

Step 2: Register it:

```javascript
app.use(requestLogger);
```

Step 3: Send a request to the API.

Step 4: Inspect the application output.

Step 5: For production, use structured logging and avoid logging passwords, tokens, or sensitive request bodies.

### 6.3 Centralized Error Handling

Scattering error-handling logic throughout controllers makes applications difficult to maintain.

A centralized error handler provides a consistent way to convert application failures into HTTP responses.

**Why this matters:**

- Ensures consistent error structures.
- Prevents accidental exposure of internal details.
- Simplifies debugging and monitoring.

#### Example: Implementing Centralized Error Handling

Step 1: Create an error-handling middleware:

```javascript
function errorHandler(err, req, res, next) {
  console.error(err);

  const status = err.status || 500;

  res.status(status).json({
    error: {
      code: err.code || "INTERNAL_ERROR",
      message: status === 500
        ? "An unexpected error occurred."
        : err.message
    }
  });
}
```

Step 2: Register it after application routes:

```javascript
app.use(errorHandler);
```

Step 3: Forward unexpected errors to the handler.

Step 4: Use appropriate status codes for known failures.

Step 5: Keep stack traces and sensitive implementation details in server-side logs, not public responses.

---

## 7. Database Integration and Persistence

Real applications need persistent storage.

An in-memory array is useful for learning, but it cannot reliably support production workloads.

### 7.1 Connecting an API to a Database

Common database options include:

- PostgreSQL.
- MySQL.
- MongoDB.
- Microsoft SQL Server.

The database should be selected according to data relationships, consistency requirements, query patterns, and operational constraints.

**Why this matters:**

- Allows information to survive application restarts.
- Supports concurrent users.
- Provides durable storage.
- Enables reliable data retrieval and updates.

#### Example: Connecting Node.js to PostgreSQL

Step 1: Install the PostgreSQL client:

```bash
npm install pg
```

Step 2: Create a database connection pool:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

module.exports = pool;
```

Step 3: Create a database table:

```sql
CREATE TABLE movies (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    year INTEGER NOT NULL
);
```

Step 4: Insert a record using parameterized SQL:

```javascript
const result = await pool.query(
  "INSERT INTO movies (title, year) VALUES ($1, $2) RETURNING *",
  [title, year]
);
```

Step 5: Return the created resource to the client.

Never build SQL statements by concatenating untrusted user input.

### 7.2 Data Models and Relationships

Applications often manage related resources.

For example:

- A user can create multiple reviews.
- A movie can have multiple reviews.
- An order can contain multiple products.

Relational databases represent these relationships using primary and foreign keys.

**Why this matters:**

- Prevents inconsistent relationships.
- Makes data retrieval more predictable.
- Supports complex business requirements.

#### Example: Modeling Movies and Reviews

Step 1: Create the movie table.

Step 2: Create the review table:

```sql
CREATE TABLE reviews (
    id BIGSERIAL PRIMARY KEY,
    movie_id BIGINT NOT NULL REFERENCES movies(id),
    rating INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment TEXT
);
```

Step 3: Create an endpoint:

```text
GET /api/v1/movies/42/reviews
```

Step 4: Query reviews using the movie identifier.

Step 5: Return the associated reviews.

Step 6: Validate that the movie exists before creating a review.

### 7.3 Transactions and Data Consistency

A database transaction groups operations into a logical unit.

The ACID principles describe important transaction properties:

- Atomicity.
- Consistency.
- Isolation.
- Durability.

For example, creating an order and reducing product inventory should not leave the system in a partially completed state.

**Why this matters:**

- Protects business data.
- Reduces partial updates.
- Supports reliable concurrent operations.

#### Example: Creating an Order Transaction

Step 1: Begin a transaction.

Step 2: Verify that the product is available.

Step 3: Create the order.

Step 4: Reduce inventory.

Step 5: Commit the transaction.

Step 6: If any operation fails, roll back the transaction.

For PostgreSQL, this can be implemented with a checked-out client and explicit `BEGIN`, `COMMIT`, and `ROLLBACK` statements.

For distributed operations involving external services, database transactions alone are not sufficient. Patterns such as the transactional outbox and saga may be appropriate.

---

## 8. REST API Security

API security must be part of the design from the beginning.

A public endpoint can expose business data, user information, and internal application functionality.

### 8.1 Authentication and Authorization

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

Common authentication mechanisms include:

- Session-based authentication.
- API keys.
- OAuth 2.0.
- OpenID Connect.
- Signed access tokens such as JWTs.

Authentication does not automatically grant permission to access every resource.

**Why this matters:**

- Prevents unauthorized access.
- Protects sensitive information.
- Enables different permission levels.
- Supports controlled access between applications.

#### Example: Protecting a Movie Management Endpoint

Step 1: A user authenticates through the identity provider.

Step 2: The application receives an access token.

Step 3: The client sends the token:

```http
Authorization: Bearer eyJ...
```

Step 4: The API validates the token's signature, issuer, audience, and expiration.

Step 5: The API evaluates the user's permissions.

Step 6: Only an authorized user can modify the movie.

Use established authentication libraries and identity providers rather than implementing cryptographic token validation yourself.

### 8.2 Protecting API Endpoints

Different endpoints may require different permissions.

For example:

| Endpoint | Public user | Administrator |
|---|---|---|
| GET movies | Allowed | Allowed |
| POST movies | Denied | Allowed |
| PATCH movies | Denied | Allowed |
| DELETE movies | Denied | Allowed |

Role-based access control (RBAC) is one common authorization model.

Other systems use attribute-based access control (ABAC), scopes, or resource ownership rules.

**Why this matters:**

- Enforces least privilege.
- Prevents users from performing unauthorized actions.
- Separates identity verification from business permissions.

#### Example: Implementing an Authorization Middleware

Step 1: Assume authentication middleware has already verified the user.

Step 2: Define a role-checking middleware:

```javascript
function requireRole(role) {
  return (req, res, next) => {
    if (!req.user || req.user.role !== role) {
      return res.status(403).json({
        error: "Insufficient permissions"
      });
    }

    next();
  };
}
```

Step 3: Protect an endpoint:

```javascript
app.delete(
  "/api/v1/movies/:id",
  authenticate,
  requireRole("admin"),
  deleteMovie
);
```

Step 4: Test with an administrator.

Step 5: Test with an authenticated user who does not have the required role.

Step 6: Verify that the second request receives `403 Forbidden`.

### 8.3 Common API Security Threats

Important threats include:

- Broken object-level authorization.
- Broken authentication.
- Excessive data exposure.
- Injection attacks.
- Security misconfiguration.
- Unrestricted resource consumption.
- Server-side request forgery.
- Sensitive information disclosure.

The OWASP API Security Top 10 is a useful reference for identifying common API risks.

**Why this matters:**

- Security vulnerabilities can expose business-critical data.
- APIs are common entry points into distributed systems.
- Preventive controls are generally less expensive than incident recovery.

#### Example: Preventing Unauthorized Object Access

Imagine user A requests:

```http
GET /api/v1/orders/100
```

The API checks that the user is authenticated but does not check ownership.

User A changes the identifier:

```http
GET /api/v1/orders/101
```

If order 101 belongs to user B, the API must not expose it.

Step 1: Authenticate the user.

Step 2: Retrieve the requested order.

Step 3: Check whether the user owns the order or has an explicitly authorized role.

Step 4: Return the resource only when access is permitted.

Step 5: Add automated tests for attempts to access another user's objects.

This is an example of object-level authorization, a critical API security responsibility.

---

## 9. API Testing and Documentation

An API is only useful when its behavior is predictable and its contract is understandable.

Testing verifies behavior, while documentation explains how clients should use the interface.

### 9.1 Testing REST Endpoints

Different testing levels serve different purposes.

- Unit tests validate isolated functions.
- Integration tests verify interactions between components.
- End-to-end tests validate complete application workflows.
- Performance tests evaluate behavior under load.

Useful tools include Jest, Vitest, Supertest, Postman, and curl.

**Why this matters:**

- Detects regressions.
- Validates expected status codes.
- Confirms data validation behavior.
- Improves confidence before deployment.

#### Example: Testing an Express Endpoint

Step 1: Install test dependencies:

```bash
npm install --save-dev jest supertest
```

Step 2: Export the Express application separately from server startup.

Step 3: Create a test:

```javascript
const request = require("supertest");
const app = require("../src/app");

describe("Movie API", () => {
  test("GET /api/v1/movies returns 200", async () => {
    const response = await request(app)
      .get("/api/v1/movies");

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty("data");
  });
});
```

Step 4: Run the test:

```bash
npx jest
```

Step 5: Add tests for invalid input, missing resources, authorization, and successful updates.

### 9.2 Automated Integration and Contract Testing

Integration tests verify that components work together.

Contract testing verifies that a service provider and its consumers agree on the API interface.

This is particularly valuable in microservices environments where teams develop independently.

**Why this matters:**

- Detects breaking changes before production.
- Improves confidence between service teams.
- Prevents unexpected consumer failures.

#### Example: Testing a Service Contract

Step 1: Define the expected response structure.

Step 2: Specify required fields and data types.

Step 3: Create a contract test for the endpoint.

Step 4: Run the test in the CI pipeline.

Step 5: Reject changes that break the agreed interface unless the contract is intentionally updated.

Tools such as Pact can support consumer-driven contract testing.

### 9.3 Documenting APIs with OpenAPI

OpenAPI is a specification for describing HTTP APIs.

It defines endpoints, methods, parameters, request bodies, responses, and security requirements.

Swagger UI can render an interactive interface from an OpenAPI document.

**Why this matters:**

- Developers can understand endpoints without inspecting source code.
- Client generation can be automated.
- API changes can be reviewed as part of normal development.
- Documentation becomes part of the delivery process.

#### Example: Defining a Movie Endpoint

Step 1: Create an OpenAPI YAML file.

Step 2: Define the endpoint:

```yaml
openapi: 3.0.3

info:
  title: Movie API
  version: 1.0.0

paths:
  /api/v1/movies:
    get:
      summary: Retrieve movies
      responses:
        "200":
          description: Movie collection
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
```

Step 3: Add schemas for request and response bodies.

Step 4: Document authentication requirements.

Step 5: Validate the specification.

Step 6: Publish the documentation alongside the application.

---

## 10. Performance, Reliability, and Scalability

A REST API must do more than return correct data.

It must remain responsive and reliable as traffic increases and dependencies become unavailable.

### 10.1 API Performance Optimization

Common performance bottlenecks include:

- Slow database queries.
- Missing indexes.
- Excessive response sizes.
- Unnecessary external API calls.
- Inefficient application code.
- Repeated requests for unchanged data.

Optimization should begin with measurement rather than assumptions.

**Why this matters:**

- Reduces response latency.
- Improves user experience.
- Decreases infrastructure consumption.
- Helps services handle higher traffic.

#### Example: Investigating a Slow Endpoint

Step 1: Measure response time.

Step 2: Inspect application traces and logs.

Step 3: Identify slow database queries.

Step 4: Review query execution plans.

Step 5: Add appropriate indexes when justified.

Step 6: Reduce unnecessary data retrieval.

Step 7: Measure again and compare the results.

### 10.2 Reliability, Timeouts, and Rate Limiting

External dependencies can fail.

A database may become unavailable, an external service may respond slowly, or a client may send too many requests.

Important reliability mechanisms include:

- Connection timeouts.
- Request deadlines.
- Rate limiting.
- Bounded retries.
- Circuit breakers.
- Health checks.

Retries must be designed carefully. Repeating a non-idempotent operation can create duplicate resources or payments.

**Why this matters:**

- Prevents uncontrolled resource consumption.
- Limits the impact of failing dependencies.
- Protects services against abusive traffic.
- Improves application stability.

#### Example: Applying API Rate Limiting

Step 1: Install a rate-limiting library:

```bash
npm install express-rate-limit
```

Step 2: Configure a limiter:

```javascript
const rateLimit = require("express-rate-limit");

const limiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false
});
```

Step 3: Apply it to API routes:

```javascript
app.use("/api", limiter);
```

Step 4: Send requests beyond the configured threshold.

Step 5: Verify that the API returns `429 Too Many Requests`.

For distributed deployments, use a shared rate-limit store rather than relying only on process-local memory.

### 10.3 Scaling REST APIs

A stateless API can often be scaled horizontally by running multiple instances behind a load balancer.

A typical architecture includes:

```text
Clients
   |
Load Balancer
   |
-------------------------
|           |           |
API 1      API 2       API 3
|           |           |
-------------------------
            |
       Database
```

However, scaling application instances does not automatically scale the database or external dependencies.

**Why this matters:**

- Supports increased traffic.
- Improves availability when instances fail.
- Enables controlled infrastructure expansion.
- Separates application scaling from persistence scaling.

#### Example: Scaling an API with Multiple Instances

Step 1: Ensure the application does not depend on local session state.

Step 2: Package the application into a container.

Step 3: Deploy multiple replicas.

Step 4: Place a load balancer in front of them.

Step 5: Configure readiness and liveness checks.

Step 6: Monitor latency, error rates, CPU, memory, and database connections.

Step 7: Adjust replica counts based on measured demand.

---

## 11. Deploying and Operating REST APIs

Building an API locally is only the beginning.

Production operation requires repeatable deployment, configuration management, monitoring, and recovery procedures.

### 11.1 Containerizing the Application

Docker packages an application and its runtime dependencies into an image.

Containers make application deployment more consistent across development, testing, and production environments.

**Why this matters:**

- Reduces environment-related differences.
- Simplifies deployment.
- Supports orchestration platforms such as Kubernetes.
- Enables reproducible builds.

#### Example: Creating a Dockerfile

Step 1: Create a `Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

USER node

CMD ["node", "src/server.js"]
```

Step 2: Build the image:

```bash
docker build -t movie-api:1.0 .
```

Step 3: Run the container:

```bash
docker run --rm \
  -p 3000:3000 \
  movie-api:1.0
```

Step 4: Test the endpoint.

Step 5: Push the image to a container registry.

For production, also use a lockfile, a suitable `.dockerignore`, image scanning, and a controlled image update strategy.

### 11.2 CI/CD and Deployment Automation

CI/CD automates the process of building, testing, and delivering application changes.

A typical pipeline includes:

1. Source code checkout.
2. Dependency installation.
3. Static analysis.
4. Unit testing.
5. Integration testing.
6. Container image build.
7. Security scanning.
8. Image publication.
9. Deployment.
10. Post-deployment validation.

**Why this matters:**

- Reduces manual deployment work.
- Improves release consistency.
- Detects defects earlier.
- Provides a repeatable delivery process.

#### Example: Creating a GitHub Actions Workflow

Step 1: Create:

```text
.github/workflows/ci.yml
```

Step 2: Add a basic workflow:

```yaml
name: Movie API CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

Step 3: Push the workflow to GitHub.

Step 4: Open a pull request.

Step 5: Verify that the pipeline runs.

Step 6: Extend it with container builds, image scanning, registry authentication, and deployment stages.

Pin third-party actions to reviewed immutable references in security-sensitive production workflows.

### 11.3 Monitoring, Logging, and Troubleshooting

Production APIs need observability.

Three important observability signals are:

- Logs.
- Metrics.
- Traces.

Logs describe events.

Metrics describe measurable behavior over time.

Traces show how requests move through distributed components.

Useful measurements include:

- Request rate.
- Error rate.
- Response latency.
- CPU and memory usage.
- Database connection usage.
- Dependency availability.

**Why this matters:**

- Helps detect problems before users report them.
- Reduces troubleshooting time.
- Reveals performance bottlenecks.
- Supports service-level objectives.

#### Example: Investigating a Production API Failure

Imagine users report that the movie API is returning `503 Service Unavailable`.

Step 1: Check service health.

Step 2: Inspect recent application logs.

Step 3: Review HTTP error-rate metrics.

Step 4: Check database availability and connection saturation.

Step 5: Inspect distributed traces to identify slow dependencies.

Step 6: Determine whether the problem originates in the application, database, network, or external service.

Step 7: Apply the appropriate recovery action.

Step 8: Document the incident and create preventive improvements.

---

## 12. Advanced REST API Design

Once the fundamentals are understood, advanced concepts help create APIs that behave reliably in complex distributed environments.

### 12.1 Idempotency and Safe Operations

An operation is idempotent when repeating the same operation has the same intended effect as performing it once.

For example, setting a resource to a particular state using PUT is generally idempotent.

POST operations are not automatically idempotent.

This distinction is important when clients retry requests after network failures.

**Why this matters:**

- Prevents duplicate operations.
- Supports reliable retry behavior.
- Improves payment and order-processing workflows.

#### Example: Implementing an Idempotent Payment Request

Step 1: The client generates a unique idempotency key.

Step 2: It sends the key with the request:

```http
POST /api/v1/payments
Idempotency-Key: payment-12345
```

Step 3: The server stores the key and processing result.

Step 4: If the same key is received again, the server returns the original result rather than creating another payment.

Step 5: Define how long idempotency records are retained and how concurrent duplicate requests are handled.

The key must be scoped appropriately, and the stored result should be associated with the authenticated client and operation.

### 12.2 Caching and Conditional Requests

Caching reduces repeated work by allowing clients or intermediate systems to reuse representations.

Common HTTP mechanisms include:

- `Cache-Control`.
- `ETag`.
- `Last-Modified`.
- `If-None-Match`.
- `If-Modified-Since`.

Caching must be designed carefully when responses contain private or user-specific information.

**Why this matters:**

- Reduces server load.
- Improves response times.
- Decreases unnecessary network traffic.
- Supports efficient content delivery.

#### Example: Using an ETag

Step 1: The server returns a resource with an ETag:

```http
HTTP/1.1 200 OK
ETag: "movie-version-42"
```

Step 2: The client stores the ETag.

Step 3: The client requests the resource again:

```http
GET /api/v1/movies/42
If-None-Match: "movie-version-42"
```

Step 4: If the resource has not changed, the server can return:

```http
HTTP/1.1 304 Not Modified
```

Step 5: The client reuses its cached representation.

### 12.3 Webhooks and Asynchronous Processing

Not every operation should be completed during the original HTTP request.

Some operations take time, such as:

- Sending emails.
- Generating reports.
- Processing videos.
- Handling large data imports.
- Integrating with external payment providers.

A common design is to accept a request, enqueue a job, and process it asynchronously.

Webhooks allow one system to notify another when an event occurs.

**Why this matters:**

- Prevents long-running requests.
- Improves responsiveness.
- Separates request handling from background processing.
- Supports event-driven integrations.

#### Example: Processing a Background Job

Step 1: A user requests a report:

```http
POST /api/v1/reports
```

Step 2: The API validates the request.

Step 3: The API creates a background job.

Step 4: Return:

```http
HTTP/1.1 202 Accepted
```

```json
{
  "jobId": "job-1001",
  "status": "processing"
}
```

Step 5: A worker processes the job.

Step 6: The client checks:

```http
GET /api/v1/reports/jobs/job-1001
```

Step 7: When processing completes, the API returns the result or a reference to it.

---

## 13. Hands-On Project: Build an Express.js Movie API

This project brings together the concepts introduced throughout the course.

The goal is to create a structured backend application that manages movie information and demonstrates practical REST API design.

### 13.1 Define the Project Architecture

The project should include:

- Express.js application.
- PostgreSQL database.
- Movie and review resources.
- Validation middleware.
- Centralized error handling.
- Authentication and authorization.
- Automated tests.
- OpenAPI documentation.
- Docker packaging.

**Why this matters:**

- Connects isolated concepts into one working system.
- Introduces realistic development decisions.
- Provides an application that can evolve into a portfolio project.

#### Example: Designing the Project Structure

Step 1: Define the main resources:

```text
Movies
Reviews
Users
```

Step 2: Define endpoint responsibilities:

```text
GET    /api/v1/movies
GET    /api/v1/movies/:id
POST   /api/v1/movies
PATCH  /api/v1/movies/:id
DELETE /api/v1/movies/:id

GET    /api/v1/movies/:id/reviews
POST   /api/v1/movies/:id/reviews
```

Step 3: Separate application layers.

Step 4: Define the database schema.

Step 5: Document authentication requirements.

Step 6: Create an implementation backlog.

### 13.2 Implement the API Endpoints

Implement the endpoints in small, testable increments.

Start with reading resources before adding write operations.

**Why this matters:**

- Makes implementation easier to debug.
- Allows early validation of API design.
- Prevents unnecessary complexity.

#### Example: Implementing the Movie Creation Workflow

Step 1: Create a POST route.

Step 2: Validate the request body.

Step 3: Call the movie service.

Step 4: Save the movie through the repository.

Step 5: Return `201 Created`.

Step 6: Add an automated test for successful creation.

Step 7: Add tests for missing fields, invalid years, and database failures.

### 13.3 Add Validation, Security, and Testing

The API must not trust client input or assume that authenticated users can perform every operation.

**Why this matters:**

- Protects the integrity of the application.
- Prevents unauthorized data access.
- Makes the application more predictable.
- Provides confidence before deployment.

#### Example: Securing the Movie Update Workflow

Step 1: Authenticate the request.

Step 2: Validate the movie identifier.

Step 3: Validate the supplied update fields.

Step 4: Check whether the user is allowed to update the resource.

Step 5: Execute the update.

Step 6: Return the updated resource.

Step 7: Test successful and unsuccessful authorization cases.

Step 8: Verify that sensitive data is not included in logs or responses.

### 13.4 Containerize and Deploy the Application

The final stage is to package the application and prepare it for deployment.

Possible targets include:

- Docker Compose for local environments.
- Kubernetes for container orchestration.
- AWS ECS or EKS for cloud deployment.
- OpenShift for enterprise Kubernetes environments.

**Why this matters:**

- Connects backend development with DevOps practices.
- Demonstrates deployment readiness.
- Introduces operational responsibilities.

#### Example: Deploying the Movie API to Kubernetes

Step 1: Build the Docker image.

Step 2: Push it to a container registry.

Step 3: Create a Kubernetes Deployment.

Step 4: Create a Service.

Step 5: Configure database connectivity using appropriate Secrets and configuration resources.

Step 6: Add readiness and liveness probes.

Step 7: Configure resource requests and limits.

Step 8: Expose the application through an Ingress or Gateway.

Step 9: Monitor application health and logs.

Step 10: Test the API from outside the cluster.

Do not store database passwords directly in container images or Git repositories.

---

## 14. Real-World REST API Scenarios

The following scenarios demonstrate how REST API principles apply to real business requirements.

### 14.1 E-Commerce Product and Order API

An e-commerce platform needs to manage products, customers, shopping carts, and orders.

**Key design considerations:**

- Product catalog endpoints.
- Inventory management.
- Order lifecycle.
- Authentication.
- Data consistency.
- Pagination and filtering.

#### Example: Creating an E-Commerce Order

Step 1: The customer retrieves available products.

Step 2: The customer adds products to a cart.

Step 3: The client submits an order request.

Step 4: The API validates the product identifiers and quantities.

Step 5: The order service checks inventory.

Step 6: The system creates the order and reserves stock.

Step 7: The payment workflow starts.

Step 8: The client receives the order status.

### 14.2 User Management and Identity API

A user management service handles registration, profile information, permissions, and account lifecycle operations.

**Key design considerations:**

- Secure authentication.
- Password handling.
- Role management.
- Personal data protection.
- Account recovery.
- Audit trails.

#### Example: Registering a New User

Step 1: Receive the registration request.

Step 2: Validate the submitted information.

Step 3: Check whether the email address is already registered.

Step 4: Hash the password using an appropriate password-hashing algorithm.

Step 5: Store the user record.

Step 6: Trigger email verification.

Step 7: Return a safe response without exposing password information.

### 14.3 Microservices Communication API

A distributed application may contain several independently deployed services.

For example:

```text
Frontend
   |
API Gateway
   |
-----------------------------
|             |             |
User       Product        Order
Service    Service        Service
```

**Key design considerations:**

- Service contracts.
- Authentication between services.
- Timeouts and retries.
- Distributed tracing.
- Failure handling.
- Data ownership.

#### Example: Processing an Order Across Services

Step 1: The client sends an order request to the API gateway.

Step 2: The gateway forwards it to the order service.

Step 3: The order service validates the customer.

Step 4: The product service verifies availability.

Step 5: The order service records the order.

Step 6: The payment service processes payment.

Step 7: The order status is updated.

Step 8: Events are published so other services can react.

For complex distributed workflows, use an explicit consistency and compensation strategy rather than assuming a single database transaction spans all services.

### 14.4 Payment Processing API

Payment systems require particularly careful API design.

A repeated request must not accidentally charge a customer multiple times.

**Key design considerations:**

- Idempotency.
- Authentication.
- Authorization.
- Payment provider integration.
- Webhook verification.
- Audit logging.
- Sensitive data protection.

#### Example: Processing a Payment

Step 1: The client submits a payment request with an idempotency key.

Step 2: The API authenticates the user.

Step 3: The payment service validates the order.

Step 4: The payment provider processes the payment.

Step 5: The application records the result.

Step 6: The API returns the payment status.

Step 7: A verified webhook updates the application if the provider reports a later payment event.

Never assume that a client-side success message proves that a payment was completed.

### 14.5 File Upload and Media API

Applications often need to accept documents, images, and other files.

File upload endpoints introduce additional security and resource-management requirements.

**Key design considerations:**

- File size limits.
- Allowed file types.
- Malware scanning.
- Object storage.
- Access permissions.
- Temporary upload URLs.
- Metadata management.

#### Example: Uploading a Profile Image

Step 1: Authenticate the user.

Step 2: Validate the file size and permitted content type.

Step 3: Generate a safe storage identifier.

Step 4: Upload the file to controlled object storage.

Step 5: Store the file metadata in the database.

Step 6: Return the resource identifier.

Step 7: Ensure only authorized users can access private files.

Do not trust the filename or MIME type supplied by the client without further validation.

---

## 15. Troubleshooting and Best Practices

Troubleshooting is a core engineering skill.

A successful developer must understand not only how to build an endpoint but also how to identify why it behaves incorrectly.

### 15.1 Diagnosing Common API Failures

Typical API problems include:

- `404 Not Found`.
- `401 Unauthorized`.
- `403 Forbidden`.
- `400 Bad Request`.
- `500 Internal Server Error`.
- Database connection failures.
- Slow response times.
- Incorrect JSON structures.

**Why this matters:**

- Reduces incident investigation time.
- Helps distinguish application defects from infrastructure failures.
- Improves production reliability.

#### Example: Troubleshooting a 500 Error

Step 1: Reproduce the failing request.

Step 2: Inspect the HTTP response.

Step 3: Search application logs using the request ID.

Step 4: Inspect the stack trace.

Step 5: Check database and external-service connectivity.

Step 6: Identify the root cause.

Step 7: Add a regression test.

Step 8: Deploy the correction through the normal delivery process.

### 15.2 Designing Maintainable APIs

Maintainability depends on consistent decisions across the application.

Recommended practices include:

- Use consistent endpoint naming.
- Document request and response formats.
- Validate all external input.
- Keep business logic outside route definitions.
- Use centralized error handling.
- Version breaking API changes.
- Apply least-privilege security.
- Avoid exposing internal database structures.
- Automate testing.
- Monitor real application behavior.

#### Example: Reviewing an API Before a Release

Step 1: Review endpoint naming.

Step 2: Check status-code consistency.

Step 3: Verify request validation.

Step 4: Review authorization rules.

Step 5: Run automated tests.

Step 6: Validate OpenAPI documentation.

Step 7: Review logging and monitoring.

Step 8: Obtain approval before production deployment.

### 15.3 Production Readiness Checklist

Before releasing an API, verify the following areas.

**Application:**

- Routes and controllers are organized.
- Input validation is implemented.
- Error handling is centralized.
- Configuration is externalized.

**Security:**

- Authentication is configured.
- Authorization is enforced.
- Secrets are protected.
- Dependencies are scanned.
- Sensitive information is excluded from logs.

**Reliability:**

- Timeouts are configured.
- Rate limiting is considered.
- Health checks are available.
- Database connections are managed.

**Delivery:**

- Automated tests run in CI.
- Images are versioned.
- Deployment is repeatable.
- Rollback procedures are documented.

**Observability:**

- Logs are collected.
- Metrics are available.
- Request correlation is supported.
- Alerts are configured.

#### Example: Performing a Production Readiness Review

Step 1: Deploy the application to a staging environment.

Step 2: Run functional and integration tests.

Step 3: Test invalid requests and unauthorized access.

Step 4: Simulate dependency failures.

Step 5: Run a load test.

Step 6: Verify dashboards and alerts.

Step 7: Confirm backup and recovery procedures.

Step 8: Approve the release only when critical requirements are satisfied.

---

## 16. REST API Interview Preparation: 100 Questions and Answers

This section consolidates the most important concepts into interview-style questions.

The answers are intentionally concise, but each question can be used as a starting point for deeper technical discussion.

### 16.1 REST Fundamentals: Questions 1–20

**1. What is an API?**

An API is an interface that allows software components to communicate through defined operations and data contracts.

**2. What does REST stand for?**

Representational State Transfer. It is an architectural style for distributed systems.

**3. Is REST a protocol?**

No. REST is an architectural style. HTTP is a common protocol used to implement REST APIs.

**4. What is a REST resource?**

A resource represents an identifiable entity, such as a user, product, movie, or order.

**5. What is a REST endpoint?**

An endpoint is a network-accessible interface, usually identified by a URL path and HTTP method.

**6. What is statelessness in REST?**

Each request must contain the information needed to process it. The server should not depend on hidden session state from previous requests.

**7. What is the client-server constraint?**

It separates client responsibilities, such as presentation, from server responsibilities, such as data management and business logic.

**8. What is cacheability?**

It means responses should indicate whether they can be stored and reused by clients or intermediaries.

**9. What is a uniform interface?**

It is a consistent way of identifying and manipulating resources across the API.

**10. What is a layered system?**

It allows intermediate components, such as gateways and proxies, to exist without requiring the client to understand the complete infrastructure.

**11. What is JSON?**

JavaScript Object Notation is a lightweight format for representing structured data.

**12. Does REST require JSON?**

No. REST can use different representations. JSON is simply a popular choice.

**13. What is the difference between REST and SOAP?**

REST is an architectural style, while SOAP is a formal messaging protocol with structured XML-based envelopes.

**14. What is the difference between REST and GraphQL?**

REST commonly exposes multiple resource-oriented endpoints. GraphQL typically provides a query interface where clients request specific fields.

**15. What is gRPC?**

gRPC is an RPC framework commonly using Protocol Buffers and HTTP/2 for efficient service communication.

**16. What is resource representation?**

It is the data representation of a resource returned or accepted by an API.

**17. What does HATEOAS mean?**

Hypermedia as the Engine of Application State. It is a REST constraint in which representations provide links that guide clients through available actions.

**18. What is a RESTful API?**

It is an API designed according to REST architectural constraints.

**19. What is the purpose of an API contract?**

It defines expected endpoints, methods, inputs, outputs, errors, and security requirements.

**20. Why is REST widely used?**

It uses familiar HTTP mechanisms, supports many programming languages, and is relatively straightforward to integrate with web and mobile applications.

### 16.2 HTTP and API Design: Questions 21–40

**21. What is the difference between GET and POST?**

GET retrieves a resource. POST submits data for processing, often creating a resource.

**22. What is the difference between PUT and PATCH?**

PUT generally replaces the target resource representation. PATCH applies partial modifications.

**23. Is GET idempotent?**

Yes. Repeating a GET request should not change the intended server state.

**24. Is POST idempotent?**

Not by default. Repeated POST requests can create multiple resources or trigger multiple operations.

**25. What does idempotency mean?**

Repeating the same operation produces the same intended effect as performing it once.

**26. What is HTTP status code 200?**

The request succeeded.

**27. What is HTTP status code 201?**

A resource was successfully created.

**28. What is HTTP status code 204?**

The request succeeded, but there is no response body.

**29. What is the difference between 401 and 403?**

401 means authentication is missing or invalid. 403 means the request is not permitted.

**30. When should an API return 404?**

When the requested resource cannot be found or is intentionally not exposed to the requester.

**31. What does HTTP 409 mean?**

The request conflicts with the current state of the resource.

**32. What does HTTP 429 mean?**

The client has exceeded a configured rate limit.

**33. What is the difference between 400 and 422?**

400 generally indicates an invalid request. 422 indicates syntactically valid content that cannot be processed semantically. API conventions should remain consistent.

**34. What is API versioning?**

It is a strategy for managing changes to an API contract while maintaining compatibility.

**35. Why use plural resource names?**

They communicate collection resources consistently, for example `/users` and `/orders`.

**36. What is pagination?**

Pagination divides large result sets into smaller responses.

**37. What is cursor-based pagination?**

It uses a position or continuation token to retrieve subsequent results, often providing more stable traversal for changing datasets.

**38. What is filtering?**

Filtering restricts returned resources according to specified criteria.

**39. What is sorting?**

Sorting determines the order in which resources are returned.

**40. What is content negotiation?**

It is the mechanism through which clients and servers agree on suitable representations, commonly using headers such as `Accept`.

### 16.3 Express.js and Implementation: Questions 41–60

**41. What is Express.js?**

Express is a lightweight web framework for Node.js that provides routing and middleware capabilities.

**42. What is middleware in Express?**

Middleware is a function that can inspect or modify requests and responses and pass control to the next middleware.

**43. What does `next()` do?**

It passes control to the next middleware function in the chain.

**44. What is routing?**

Routing maps incoming HTTP methods and paths to application handlers.

**45. What is a controller?**

A controller handles the HTTP request and constructs the appropriate response.

**46. What is a service layer?**

It contains business logic independently of HTTP-specific concerns.

**47. What is a repository layer?**

It encapsulates data access operations.

**48. What does `express.json()` do?**

It parses incoming JSON request bodies and makes the parsed data available through `req.body`.

**49. What is `req.params`?**

It contains route parameters, such as the `id` in `/movies/:id`.

**50. What is `req.query`?**

It contains query-string parameters, such as `page=2` or `genre=scifi`.

**51. What is `req.body`?**

It contains parsed request-body data when suitable body-parsing middleware is configured.

**52. How do you handle errors in Express?**

Use centralized error-handling middleware and forward errors to it.

**53. What is the purpose of environment variables?**

They provide external configuration, such as ports, database connection details, and runtime settings.

**54. Why should database queries use parameters?**

Parameterized queries help prevent SQL injection by separating query structure from user-supplied values.

**55. What is asynchronous programming in Node.js?**

It allows operations such as database calls and network requests to be handled without blocking the main JavaScript execution flow while waiting for completion.

**56. What is the purpose of async/await?**

It provides a readable syntax for working with promises.

**57. How do you validate incoming data?**

Use schema-based or explicit validation before processing the request.

**58. Why should route handlers remain small?**

Small handlers are easier to understand, test, and maintain. Business logic belongs in appropriate application layers.

**59. What is dependency injection?**

It is a design technique where dependencies are supplied to a component rather than created internally.

**60. How can an Express API be tested?**

Use unit and integration testing tools such as Jest, Vitest, and Supertest.

### 16.4 Security and Testing: Questions 61–80

**61. What is authentication?**

Authentication verifies the identity of a user or system.

**62. What is authorization?**

Authorization determines which actions an authenticated identity is allowed to perform.

**63. What is JWT?**

JSON Web Token is a compact token format that can carry signed claims between parties.

**64. Is JWT automatically encrypted?**

No. A typical signed JWT protects integrity but does not hide its payload. Encryption requires a different token format and appropriate configuration.

**65. What is OAuth 2.0?**

It is an authorization framework that allows clients to obtain limited access to protected resources.

**66. What is OpenID Connect?**

It is an identity layer built on OAuth 2.0 that provides standardized authentication capabilities.

**67. What is RBAC?**

Role-Based Access Control assigns permissions through roles.

**68. What is the principle of least privilege?**

Users and services receive only the permissions necessary to perform their tasks.

**69. What is CORS?**

Cross-Origin Resource Sharing is a browser security mechanism that controls whether web pages can access resources from other origins.

**70. Does CORS replace API authentication?**

No. CORS is not an authentication or authorization mechanism.

**71. What is SQL injection?**

It is an attack in which malicious input influences the structure of a database query.

**72. How can SQL injection be prevented?**

Use parameterized queries, safe database libraries, validation, and least-privilege database accounts.

**73. What is rate limiting?**

It restricts how frequently a client can make requests within a defined period.

**74. What is input validation?**

It checks whether incoming data meets the API's expected structure and business rules.

**75. What is the OWASP API Security Top 10?**

It is a reference identifying important API security risk categories.

**76. What is unit testing?**

It tests individual functions or components in isolation.

**77. What is integration testing?**

It tests whether multiple application components work together correctly.

**78. What is end-to-end testing?**

It tests complete workflows from the perspective of a client or user.

**79. What is contract testing?**

It verifies that service interactions conform to an agreed interface contract.

**80. What is OpenAPI?**

It is a specification for describing HTTP APIs in a machine-readable format.

### 16.5 Production and Advanced Concepts: Questions 81–100

**81. What is API caching?**

Caching stores reusable responses to reduce repeated processing and network traffic.

**82. What is an ETag?**

An entity tag is a validator identifying a particular representation of a resource.

**83. What is a 304 response?**

It indicates that a cached representation can still be reused because it has not changed according to the relevant conditional request.

**84. What is a load balancer?**

It distributes incoming traffic across multiple application instances.

**85. What is horizontal scaling?**

It increases capacity by adding more application instances.

**86. What is vertical scaling?**

It increases the resources available to an existing instance.

**87. Why are timeouts important?**

They prevent requests from waiting indefinitely for slow or unavailable dependencies.

**88. What is a circuit breaker?**

It temporarily stops calls to a failing dependency to reduce cascading failures and allow recovery.

**89. Why should retries be bounded?**

Uncontrolled retries can increase load and make outages worse.

**90. What is a health check endpoint?**

It provides information about application health or readiness for infrastructure and monitoring systems.

**91. What is the difference between liveness and readiness?**

Liveness indicates whether a process should be restarted. Readiness indicates whether it should receive traffic.

**92. What is observability?**

It is the ability to understand internal system behavior through outputs such as logs, metrics, and traces.

**93. What is distributed tracing?**

It follows a request across multiple services to reveal execution paths and latency.

**94. Why use correlation IDs?**

They allow related logs and operations to be associated with a particular request or workflow.

**95. What is a webhook?**

A webhook is an HTTP-based notification sent by one system to another when a defined event occurs.

**96. What is asynchronous processing?**

It moves longer-running work outside the immediate request-response cycle, commonly using queues and workers.

**97. Why use Docker for REST APIs?**

Docker packages an application and its dependencies into a reproducible deployment artifact.

**98. What is CI/CD?**

Continuous Integration and Continuous Delivery or Deployment automate the validation and release of software changes.

**99. Why should APIs be monitored?**

Monitoring helps identify errors, latency, resource exhaustion, and service availability problems.

**100. What makes a production-ready REST API?**

A production-ready API combines consistent resource design, validation, security, persistence, automated testing, documentation, observability, reliability, and repeatable deployment.

---

## 17. Final Learning Path and Practical Exercises

Learning REST API development requires more than memorizing HTTP methods.

The objective is to understand how clients, application components, databases, infrastructure, and external services work together.

### 17.1 Recommended Learning Sequence

Follow this progression:

1. Understand HTTP and REST principles.
2. Learn resource-oriented endpoint design.
3. Build basic Express routes.
4. Implement CRUD operations.
5. Introduce a database.
6. Organize the application into layers.
7. Add validation and centralized error handling.
8. Implement authentication and authorization.
9. Write automated tests.
10. Document the API with OpenAPI.
11. Containerize the application.
12. Build a CI/CD pipeline.
13. Deploy and monitor the application.

**Why this matters:**

- Prevents learning tools without understanding their purpose.
- Builds knowledge progressively.
- Connects software engineering with real operational responsibilities.

### 17.2 Practical Exercises

Use the following exercises to strengthen your understanding.

**Beginner:**

- Create a health-check endpoint.
- Implement a GET endpoint.
- Build a basic CRUD API.
- Return consistent JSON responses.
- Test endpoints using curl.

**Intermediate:**

- Integrate PostgreSQL.
- Implement filtering and pagination.
- Add request validation.
- Introduce centralized error handling.
- Write integration tests.

**Advanced:**

- Implement OAuth 2.0 or OpenID Connect integration.
- Add role-based authorization.
- Implement rate limiting.
- Create OpenAPI documentation.
- Add distributed tracing.
- Containerize the application.
- Deploy it to Kubernetes or OpenShift.
- Build a CI/CD pipeline.

### 17.3 Final Knowledge Assessment

Before considering the course complete, make sure you can answer these questions:

- Can you explain how an HTTP request reaches an Express endpoint?
- Can you distinguish between REST architectural constraints and HTTP features?
- Can you design resource-oriented URLs?
- Can you choose appropriate HTTP methods and status codes?
- Can you validate incoming data?
- Can you organize controllers, services, and repositories?
- Can you integrate a relational database?
- Can you implement authentication and authorization?
- Can you test an API automatically?
- Can you document an API contract?
- Can you identify performance bottlenecks?
- Can you containerize and deploy an API?
- Can you troubleshoot a production failure?

If you can explain these concepts and demonstrate them in a working project, you have moved beyond simply knowing REST terminology. You understand how to design, implement, and operate an API.

---

# Conclusion

REST APIs are a fundamental building block of modern software architecture.

They connect frontend applications, backend services, mobile clients, databases, cloud platforms, and distributed systems.

Understanding REST means understanding more than HTTP methods and JSON responses. It means designing reliable interfaces, protecting resources, handling failures, maintaining compatibility, and making applications observable.

The best way to develop this knowledge is to build something real.

Start with a small Express.js application. Add persistence, validation, authentication, testing, and documentation. Then containerize it and deploy it to a Kubernetes environment.

Each step introduces another part of the engineering lifecycle.

**Learn the principles. Build the interface. Test the behavior. Secure the resources. Automate the delivery. Operate the service.**

That is how you move from learning REST APIs to engineering production-ready backend systems.
{% endraw %}
