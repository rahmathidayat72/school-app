# School App API

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?style=flat-square&logo=go&logoColor=white)
![Echo](https://img.shields.io/badge/Echo-v4-00ADD8?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

REST API for a school management system: user registration and management, JWT login, and subject (*mata pelajaran*) management. Built with Echo, GORM, and PostgreSQL, using a feature-based layered structure (data → service → handler).

## Tech stack

- **Go** with the [Echo v4](https://echo.labstack.com) framework
- **GORM** with the PostgreSQL driver
- **JWT** authentication (Echo JWT middleware)
- **godotenv** for configuration
- My own helper library, [golang-module](https://github.com/rahmathidayat72/golang-module)

## Project structure

```text
├── config/        # Reads environment variables / local.env
├── database/      # PostgreSQL connection
├── features/
│   ├── auth/      # Login
│   ├── user/      # User CRUD
│   └── mapel/     # Subject CRUD
├── helpers/       # Logging middleware and utilities
└── main.go        # Routes and server (port 8080)
```

## Getting started

1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/rahmathidayat72/school-app.git
   cd school-app
   go mod download
   ```
2. Copy `example.env` to `local.env` and fill in your values:
   ```bash
   export DBHOST=localhost
   export DBUSER=postgres
   export DBPASS=your_password
   export DBNAME=school_db
   export DBPORT=5432
   export JWT_SECRET=your_secret
   export JWT_TIME_DURATION=24
   ```
3. Run the server:
   ```bash
   go run main.go
   ```
   The API listens on `http://localhost:8080`.

## API endpoints

Base path: `/api/v1`. Endpoints marked 🔒 need `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/home` | Health check |
| POST | `/register` | Register a user |
| POST | `/auth/login` | Log in and receive a JWT |
| GET 🔒 | `/user/listuser` | List users |
| GET 🔒 | `/user/detail-id/:id` | User detail by ID |
| GET 🔒 | `/user/detail-user` | User detail by name |
| POST 🔒 | `/user/update` | Update a user |
| DELETE 🔒 | `/user/delete` | Delete a user |
| POST 🔒 | `/mapel/insert` | Add a subject |
| GET 🔒 | `/mapel/list-mapel` | List subjects |
| POST 🔒 | `/mapel/update` | Update a subject |
| DELETE 🔒 | `/mapel/delete` | Delete a subject |

---

## 🇮🇩 Ringkasan

REST API sistem sekolah untuk registrasi dan pengelolaan user, login JWT, dan pengelolaan mata pelajaran. Dibangun dengan Go (Echo), GORM, dan PostgreSQL. Salin `example.env` menjadi `local.env`, isi konfigurasi database dan JWT, lalu jalankan `go run main.go` (port 8080).
