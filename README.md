# Task Flow - Laravel To-Do Application

A simple, sleek, and high-performance Laravel To-Do web application built with SQLite, featuring a modern glassmorphic interface and smooth interactions.

---

## Prerequisites

Before setting up the project, make sure you have the following installed on your machine:
- **PHP** (v8.2 or higher)
- **Composer** (PHP Package Manager)
- **SQLite3**

*Note: If you are using the pre-configured local environment set up during development, PHP 8.3 and Composer are located at:*
`C:\Users\User\AppData\Local\Microsoft\WinGet\Packages\PHP.PHP.8.3_Microsoft.Winget.Source_8wekyb3d8bbwe`

---

## Step-by-Step Setup Guide

Follow these steps to run the application locally:

### 1. Navigate to the Project Directory
Open your terminal (PowerShell or Command Prompt) and change directory into the Laravel project folder:
```bash
cd todo-app
```

### 2. Configure Environment Environment File
The environment configuration file `.env` has already been generated during initialization. If it is missing, create it by copying the template:
```bash
cp .env.example .env
```

### 3. Install PHP Dependencies
Run Composer to download and install all vendor packages:
```bash
composer install
```

### 4. Database Setup (SQLite)
Laravel is configured to use SQLite. Ensure the SQLite database file exists under the `database` folder.
* **On Windows (PowerShell):**
  ```powershell
  New-Item -Path "database/database.sqlite" -ItemType File -Force
  ```
* **On macOS/Linux:**
  ```bash
  touch database/database.sqlite
  ```

### 5. Run Database Migrations
Create the tables (`users`, `todos`, etc.) in the SQLite database:
```bash
php artisan migrate
```

### 6. Start the Local Server
Launch the PHP built-in web server:
```bash
php artisan serve
```

By default, the server will start at **[http://127.0.0.1:8000](http://127.0.0.1:8000)**. Open this address in your favorite web browser to test the application!

---

## Running Tests
To verify that everything is running correctly, execute the PHPUnit test suite:
```bash
php artisan test
```
