# BiteMenu — Full-Stack Food Ordering Application

BiteMenu is a full-stack web application for browsing food menus, managing shopping carts and administering food items. It combines a React frontend with a Java Spring Boot REST API and PostgreSQL, with JWT-based authentication, Google sign-in and role-based authorization.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Features

### Customer
- Register and sign in using a username or email and password.
- Sign in with Google using OAuth 2.0 and select a username during first-time onboarding.
- Browse food items, search the menu and filter by category.
- Add food items to a cart, update quantities and remove items.
- View a cart associated with the authenticated user.

### Administrator
- Create, edit and delete food menu items.
- Manage food details, categories, prices and uploaded images.
- Access protected menu-management functionality through role-based authorization.

### Backend and infrastructure
- RESTful APIs built with Spring Boot.
- Authentication using JWT and Google OAuth 2.0.
- Password hashing using BCrypt for local accounts.
- Database persistence using Spring Data JPA and Hibernate.
- PostgreSQL relational database with unique user and cart constraints.
- Containerized frontend, backend and database using Docker Compose.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React.js, Vite, Redux Toolkit, JavaScript, Tailwind CSS, React Toastify |
| Backend | Java, Spring Boot, Spring Web, Maven |
| Security | Spring Security, JWT, OAuth 2.0, BCrypt |
| Persistence | Spring Data JPA, Hibernate ORM |
| Database | PostgreSQL |
| Deployment | Docker, Docker Compose, Nginx |
| Version control | Git, GitHub |

## Application Screenshots


## Application Screenshots

### Home Page

<img src="screenshots/home.png" alt="Home Page" width="100%"/>

### Authentication

| Login | Registration |
|:---:|:---:|
| <img src="screenshots/login.png" width="100%"/> | <img src="screenshots/register.png" width="100%"/> |

### Customer Features

| Category Filtering | Shopping Cart |
|:---:|:---:|
| <img src="screenshots/category-filter.png" width="100%"/> | <img src="screenshots/cart.png" width="100%"/> |

### Admin Dashboard

<img src="screenshots/admin-home.png" alt="Admin Dashboard" width="100%"/>

### Admin Edit Food Menu Dashboard

<img src="screenshots/admin-editDashboard.png" alt="Admin Edit Food Menu Dashboard" width="100%"/>

### Food Menu Management

| Add Food Item | Edit Food Item |
|:---:|:---:|
| <img src="screenshots/addFood.png" width="100%"/> | <img src="screenshots/admin-editFood.png" width="100%"/> |

## Technical Demonstration

### REST API Testing

<img src="screenshots/postman.png" alt="REST API Testing using Postman" width="100%"/>

### Database Schema

<img src="screenshots/database-schema.png" alt="PostgreSQL Database Schema" width="100%"/>

### Docker Containerization

<img src="screenshots/docker.png" alt="Docker Containers" width="100%"/>


## System Architecture

```mermaid
flowchart LR
    U[Customer / Administrator] --> F[React Frontend]
    F -->|HTTP / JSON / Bearer JWT| B[Spring Boot REST API]
    B --> S[Spring Security]
    S --> L[Business Logic]
    L --> J[Spring Data JPA / Hibernate]
    J --> D[(PostgreSQL)]
    S <-->|OAuth 2.0| G[Google Identity Provider]
    L --> I[Food Image Storage]
```

The frontend handles presentation, navigation and client-side state. Spring Boot exposes REST endpoints, enforces authentication and authorization, and manages business logic. Spring Data JPA connects the application to PostgreSQL.

## Database Design

The primary entities are users, food items and cart items. Each cart item associates a user with a food item and records its quantity.

```mermaid
erDiagram
    USERS ||--o{ CART_ITEMS : owns
    FOOD_ITEMS ||--o{ CART_ITEMS : references
    USERS {
        bigint id PK
        string username UK
        string email UK
        string password
        string role
        string display_name
        string google_id UK
    }
    FOOD_ITEMS {
        bigint id PK
        string food_name
        string food_category
        string food_type
        string food_image
        float price
        int food_quantity
    }
    CART_ITEMS {
        bigint id PK
        bigint user_id FK
        bigint food_id FK
        int quantity
    }
```

A composite unique constraint on `(user_id, food_id)` prevents duplicate cart entries for the same user and food item.

## REST API Overview

### Authentication and user management

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/register` | Register a local user |
| POST | `/login` | Authenticate a user and obtain a JWT |
| GET | `/auth/me` | Retrieve the authenticated user's profile |
| GET | `/auth/google/status` | Check Google sign-in registration status |
| POST | `/auth/google/register` | Complete first-time Google user registration |

### Food menu

| Method | Endpoint | Access |
| --- | --- | --- |
| GET | `/foods` | Public |
| POST | `/foods` | Admin |
| PUT | `/foods/{id}` | Admin |
| DELETE | `/foods/{id}` | Admin |

### Shopping cart

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/cart` | Retrieve the authenticated user's cart |
| POST | `/cart/{foodId}` | Add a food item to the cart |
| PUT | `/cart/{foodId}?quantity=2` | Update item quantity |
| DELETE | `/cart/{foodId}` | Remove an item |
| DELETE | `/cart` | Clear the cart |

Cart APIs require authentication. For JWT-protected endpoints, include the following header:

```http
Authorization: Bearer <access_token>
```

> Google onboarding uses the OAuth session before issuing the application's JWT. API paths and request payloads should be kept in sync with the backend controllers.

## Getting Started

### Prerequisites

- Git
- Java 21 and Maven (for local backend development)
- Node.js and npm compatible with the frontend's Vite version
- PostgreSQL (for non-containerized setup)
- Docker and Docker Compose (for containerized setup)

### 1. Clone the repository

```bash
git clone https://github.com/ayuGit11/BiteMenu.git
cd BiteMenu
```

### 2. Configure application settings

Configure the backend database connection, JWT signing secret and Google OAuth 2.0 credentials using environment variables or a private local configuration file.

Common Spring Boot settings include:

| Setting | Description |
| --- | --- |
| `SPRING_DATASOURCE_URL` | JDBC connection URL |
| `SPRING_DATASOURCE_USERNAME` | PostgreSQL user |
| `SPRING_DATASOURCE_PASSWORD` | PostgreSQL password |
| `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| JWT signing secret | Use the property or environment variable expected by the backend configuration |

For local Google OAuth setup, register the backend callback URL (typically `http://localhost:8080/login/oauth2/code/google`) in your OAuth client configuration. Check the backend's configuration before use.

Keep credentials out of version control. Do not publish real values in the README or sample configuration files.

### 3. Run using Docker Compose

From the repository root on the branch containing the Docker Compose configuration, supply the required configuration for each service and run:

```bash
docker compose up --build
```

The development configuration is intended to expose:

| Service | Address |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080 |
| PostgreSQL | localhost:5433 |

Inside the Compose network, the backend connects to the database using the database service hostname and its internal PostgreSQL port (typically `db:5432`).

To stop the containers:

```bash
docker compose down
```

### Alternative: Run locally

Create a PostgreSQL database and configure the Spring Boot datasource. Then start the backend in the directory containing its `pom.xml`:

```bash
cd Backend
mvn spring-boot:run
```

In a separate terminal, start the frontend from the repository root:

```bash
cd frontend
npm install
npm run dev
```

If the Maven project is nested inside `Backend/`, run the Maven command in that nested project directory instead. Check the frontend API base URL and backend CORS settings if the services run on different ports.

## Repository Organization

```text
BiteMenu/
├── Backend/       # Spring Boot application
├── frontend/      # React application
└── README.md      # Project documentation
```

Docker build and Compose configuration are maintained with the containerized version of the project.

## Security Approach

- JWT-based access to authenticated REST endpoints.
- BCrypt password hashing for local authentication.
- Google OAuth 2.0 sign-in and account onboarding.
- USER and ADMIN authorization roles.
- Backend authorization checks for administrative menu operations.
- Unique database constraints for usernames, emails and cart entries.

## Future Enhancements

- Persistent order history and order status management.
- Payment integration in a separate checkout workflow.
- Automated integration and end-to-end tests.
- Production deployment and CI/CD.

## Author

**Ayushi Yadav** — Java Backend & Full-Stack Developer

[GitHub Profile](https://github.com/ayuGit11) · [Project Repository](https://github.com/ayuGit11/BiteMenu)
