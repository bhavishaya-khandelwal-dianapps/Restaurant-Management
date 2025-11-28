# Restaurant-Management
Restaurant Management Backend (Go)  A production-ready, clean-architecture backend system for managing restaurants built in Go.



🚀 Features

User Management: Admin, Waiters, Cashiers, and Chefs

Table Management: Track restaurant tables and occupancy

Menu & Food Items: Manage menus and individual food items

Orders & Order Items: Create, update, and track orders with multiple items

Invoices: Generate invoices per order

Notes: Add special notes for orders or users (e.g., VIP requests, preferences)

Clean Architecture: Modular, scalable, and maintainable codebase

Production-ready folder structure: Separate layers for handlers, services, repositories, models, routes, middleware, and utilities

Database support: Designed for PostgreSQL (can be extended to others)




🗂️ Folder Structure

restaurant-backend/
│
├── cmd/
│   └── server/
│       └── main.go                # Start the server
│
├── internal/
│   ├── config/                    # Env configs, initialization
│   │   └── config.go
│   │
│   ├── database/                  # DB connection, migrations
│   │   └── database.go
│   │
│   ├── models/                    # All database models (structs)
│   │   ├── food.go
│   │   ├── invoice.go
│   │   ├── menu.go
│   │   ├── note.go
│   │   ├── order.go
│   │   ├── orderItem.go
│   │   ├── table.go
│   │   └── user.go
│   │
│   ├── repositories/              # Database queries (CRUD)
│   │   ├── foodRepo.go
│   │   ├── invoiceRepo.go
│   │   ├── menuRepo.go
│   │   ├── noteRepo.go
│   │   ├── orderRepo.go
│   │   ├── orderItemRepo.go
│   │   ├── tableRepo.go
│   │   └── userRepo.go
│   │
│   ├── services/                  # Business logic
│   │   ├── foodService.go
│   │   ├── invoiceService.go
│   │   ├── menuService.go
│   │   ├── noteService.go
│   │   ├── orderService.go
│   │   ├── orderItemService.go
│   │   ├── tableService.go
│   │   └── userService.go
│   │
│   ├── controllers/                  # HTTP handlers (controllers)
│   │   ├── foodController.go
│   │   ├── invoiceController.go
│   │   ├── menuController.go
│   │   ├── noteController.go
│   │   ├── orderController.go
│   │   ├── orderItemController.go
│   │   ├── tableController.go
│   │   └── userController.go
│   │
│   ├── routes/                    # Route groups
│   │   └── routes.go
│   │
│   ├── middlewares/                # Auth, logging, rate limiting
│   │   └── auth.go
│   │
│   ├── utils/                     # Helpers (hash, token, response)
│   │   └── utils.go
│   │
│   └── validations/               # Request validation
│       ├── foodValidation.go
│       └── userValidation.go
│
├── pkg/                           # Public reusable packages
│   └── logger/
│
├── go.mod
└── go.sum




📦 Technology Stack

Language: Go (Golang)

Database: PostgreSQL (GORM ORM)

HTTP Router: Gorilla Mux / Chi

Validation: Go Playground Validator / Custom validation

Background Tasks: Goroutines and worker pools (optional)

🔗 Model Relationships

User → Orders, Invoices, Notes

Table → Orders

Menu → Foods

Food → OrderItems

Order → OrderItems, Invoice, Notes

⚡ Getting Started

Clone the repository:

git clone https://github.com/bhavishaya-khandelwal-dianapps/Restaurant-Management.git
cd restaurant-backend


Setup environment variables:

cp .env.example .env


Run database migrations:

go run cmd/server/main.go


Start the server:

make run
