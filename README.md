# 🌍 Rovera – Travel Booking Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

Rovera is a travel booking web application that allows users to explore and book various travel services including **destinations**, **accommodations**, **transportation**, and **checkout** functionalities. The project is divided into two main parts: a **Front-End** static interface and a **Back-End** REST API server.

---

## 📁 Project Structure

```
rovera/
├── FE-2-Bandung-8/        # Front-End (Static HTML/CSS/JS)
└── BE-2-Bandung-8/        # Back-End (Node.js + Express + Prisma)
```

---

## 🎨 Front-End (`FE-2-Bandung-8/`)

The front-end is built with **pure HTML, CSS, and Vanilla JavaScript** — no frameworks required.

### 📄 Pages & Files

| File                    | Description                                                                |
| ----------------------- | -------------------------------------------------------------------------- |
| `index.html`            | Main landing page of the website                                           |
| `css/style.css`         | Core stylesheet for layout, colors, typography, and components             |
| `css/media-queries.css` | Responsive design rules for various screen sizes (mobile, tablet, desktop) |
| `js/script.js`          | Handles UI interactions, DOM manipulation, and page rendering logic        |
| `js/api.js`             | Handles all HTTP requests to the Back-End REST API using `fetch()`         |

### 🖼️ Assets

| Folder                   | Description                                             |
| ------------------------ | ------------------------------------------------------- |
| `assets/banner/`         | Hero/banner images displayed on the landing page        |
| `assets/companyprofile/` | Images related to the company profile section           |
| `assets/feature/`        | Icons or images used in the features/highlights section |

### ⚙️ Front-End Features

- **Landing Page** — A visually appealing homepage with banners, featured destinations, and navigation.
- **Destination Browsing** — Users can view available travel destinations fetched dynamically from the API.
- **Accommodation Listings** — Displays available accommodations per destination.
- **Transportation Options** — Shows available transportation choices.
- **Checkout Flow** — Users can proceed to book and checkout their selected travel packages.
- **Responsive Design** — The layout adapts across mobile, tablet, and desktop screens via `media-queries.css`.
- **API Integration** — All data is fetched dynamically from the back-end using `js/api.js`, keeping the front-end decoupled from the data layer.

---

## 🛠️ Back-End (`BE-2-Bandung-8/`)

The back-end is built with **Node.js**, **Express.js**, and **Prisma ORM**, connected to a relational database.

### 📄 Files & Folders

| File/Folder            | Description                                                             |
| ---------------------- | ----------------------------------------------------------------------- |
| `app.js`               | Entry point of the server — initializes Express, middleware, and routes |
| `package.json`         | Project metadata and dependencies                                       |
| `.env.example`         | Template for environment variables (database URL, port, etc.)           |
| `config/prisma.js`     | Prisma client instance used across the application                      |
| `prisma/schema.prisma` | Defines the database schema (models, relations, field types)            |
| `prisma/migrations/`   | Auto-generated migration history for database versioning                |
| `routes/`              | Contains all route handler files                                        |

### 🗂️ API Routes

| Route File                 | Endpoint Prefix    | Description                                |
| -------------------------- | ------------------ | ------------------------------------------ |
| `destination.routes.js`    | `/destinations`    | CRUD operations for travel destinations    |
| `accommodation.routes.js`  | `/accommodations`  | CRUD operations for accommodation listings |
| `transportation.routes.js` | `/transportations` | CRUD operations for transportation options |
| `checkout.routes.js`       | `/checkout`        | Handles booking/checkout transactions      |

### 🗄️ Database

- **ORM**: [Prisma](https://www.prisma.io/) — provides type-safe database queries and schema management.
- **Migrations**: Located in `prisma/migrations/`, tracking all schema changes from initialization (`20231202075156_init`) onward.
- **Config**: The Prisma client is instantiated in `config/prisma.js` and shared across all route handlers.

### ⚙️ Back-End Features

- **RESTful API** — Follows REST conventions for all resources.
- **Modular Routing** — Each resource (destination, accommodation, transportation, checkout) has its own dedicated route file.
- **Prisma ORM** — Simplifies database interactions with an auto-generated, type-safe query builder.
- **Environment Configuration** — Sensitive data such as database credentials and server port are managed via `.env` (see `.env.example`).
- **Database Migrations** — Schema changes are version-controlled using Prisma's migration system.

---

## 🚀 Getting Started

### Back-End Setup

```bash
# Navigate to the back-end directory
cd BE-2-Bandung-8

# Install dependencies
npm install

# Copy and configure environment variables
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
npx prisma migrate deploy

# Start the server
node app.js
```

### Front-End Setup

```bash
# Navigate to the front-end directory
cd FE-2-Bandung-8

# Open index.html in your browser, or use a live server
# Example using VS Code Live Server extension:
# Right-click index.html → "Open with Live Server"
```

---

## 🔗 Tech Stack

| Layer     | Technology                                    |
| --------- | --------------------------------------------- |
| Front-End | HTML5, CSS3, Vanilla JavaScript               |
| Back-End  | Node.js, Express.js                           |
| ORM       | Prisma                                        |
| Database  | Relational DB (PostgreSQL / MySQL via Prisma) |
| API Style | RESTful                                       |

---

## 👥 Team

**Bandung Batch 2 - Group 8**
