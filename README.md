# University Notes Hub 📚

A web-based platform for sharing and managing university course notes across different departments. This project was developed for the **DBMS Course** using Node.js, Express, and MySQL.

## 🚀 Features
* **User Roles:** Admin (manage content/users) and Students (upload/download notes).
* **File Management:** Upload PDF, DOC, PPT files with descriptions.
* **Approval System:** Admin must approve notes before they become visible to other students.
* **Dashboard:** Analytics for total courses, departments, and active notes.
* **Security:** Session-based authentication and password hashing.

## 🛠️ Prerequisites
Before running the project, ensure you have the following installed:
* [Node.js](https://nodejs.org/)
* [MySQL Server](https://dev.mysql.com/downloads/mysql/)

## ⚙️ Installation Guide

1.  **Download the Project**
    Download the ZIP file from GitHub or clone the repository:
    ```bash
    git clone [https://github.com/YOUR-USERNAME/University-Notes-Hub.git](https://github.com/YOUR-USERNAME/University-Notes-Hub.git)
    cd University-Notes-Hub
    ```

2.  **Install Dependencies**
    Open your terminal in the project folder and run:
    ```bash
    npm install
    ```
    *(This installs the required packages like `express`, `mysql2`, `multer`, etc.)*

3.  **Database Setup**
    * Open your MySQL Workbench or Command Line.
    * Run the script provided in `database.sql`.
    * This will create the database `university_notes_hub` and the required tables (`users`, `departments`, `courses`, `notes`).

4.  **Configure Database Connection**
    * Open `server.js` in a code editor.
    * Locate the database connection settings (around line 73).
    * Update the **password** field to match your local MySQL root password:
        ```javascript
        const pool = mysql.createPool({
            host: 'localhost',
            user: 'root',
            password: 'YOUR_MYSQL_PASSWORD', // <-- Update this to your local DB password
            database: 'university_notes_hub',
            waitForConnections: true,
            connectionLimit: 10,
            queueLimit: 0
        });
        ```

## ▶️ How to Run
1.  Start the server:
    ```bash
    npm start
    ```
2.  Open your browser and go to:
    `http://localhost:3000`

## 🔑 Login Credentials
The database comes with a pre-configured admin account for testing:

* **Admin Username:** `admin`
* **Admin Password:** `admin123`

*You can register new student accounts directly from the login page.*

## 📂 Project Structure
* `server.js` - Main application server and API endpoints.
* `database.sql` - Database schema and initial data.
* `index.html` - Frontend interface (Single Page Application).
* `uploads/` - Directory where note files are stored.
