# 🏥 Hospital Management System

[![Java](https://img.shields.io/badge/Java-OpenJDK%2017-007396?logo=openjdk)](https://openjdk.org/)
[![JavaFX](https://img.shields.io/badge/JavaFX-17.0.10-52d3aa?logo=java)](https://openjfx.io)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-3.9.9-C71A36?logo=apachemaven)](https://maven.apache.org/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-4CAF50)](./LICENSE)

---

## 📖 What Is This Project?

**Hospital Management System** is a desktop application built with **Java + JavaFX** that helps healthcare facilities manage their day-to-day operations — all from a single unified interface.

Whether you are a hospital administrator, receptionist, doctor, pharmacist, cashier, or lab assistant, this system has a dedicated module for you.

---

## ✨ Key Features

| Module | What It Does |
|---|---|
| 👤 Patient Registration | Register new patients and manage their personal records |
| 📅 Appointments | Book, view, and manage doctor appointments |
| 📋 Medical Records | Store and retrieve patient history and prescriptions |
| 💊 Pharmacy Billing | Generate bills for medicines dispensed at the pharmacy |
| 📦 Inventory Control | Track and update pharmacy stock levels |
| 🔬 Lab Assistant | Manage lab tests and results |
| 💬 Messaging | Internal messaging between system users |

---

## 👥 User Roles

The system supports **six user roles**, each with its own dedicated dashboard:

1. **Admin** — Full system access; manages users and configuration
2. **Receptionist** — Patient registration and appointment scheduling
3. **Doctor** — Viewing patient records and writing prescriptions
4. **Pharmacist** — Dispensing medicines and managing stock
5. **Cashier** — Billing and payment management
6. **Lab Assistant** — Managing lab tests and reports

> All user credentials are stored in the `sys_user` table of the database (see [Authentication](#-authentication) below).

---

## 🗺️ System Architecture

The diagram below shows how the system components interact with each other:

![Component Interactions](./screenshots/componentInteractions2.png)

---

## ⚙️ Setting Up the Project

Follow these steps carefully to get the project running on your local machine.

---

### ✅ Step 1 — Prerequisites

Make sure the following tools are installed on your computer before you begin:

| Tool | Version | Download |
|---|---|---|
| Java (JDK) | 17 or higher | [OpenJDK 17](https://openjdk.org/) |
| JavaFX SDK | 17.0.10 | [openjfx.io](https://openjfx.io) |
| MySQL Server | 8.x | [mysql.com](https://www.mysql.com/) |
| Maven | 3.9+ | [maven.apache.org](https://maven.apache.org/) |

> **Tip:** You can verify your installations by running `java -version`, `mvn -version`, and `mysql --version` in your terminal.

---

### ✅ Step 2 — Set Up the MySQL Database

1. **Start your MySQL server** (via XAMPP, MySQL Workbench, or the command line).

2. **Create a new database** named `HMS`:

```sql
CREATE DATABASE HMS;
```

3. **Import the provided SQL dump** to populate the database with tables and dummy data:

```bash
mysql -u root -p HMS < database/hms_db.sql
```

Or use MySQL Workbench → `Server > Data Import` → select `database/hms_db.sql`.

---

### ✅ Step 3 — Configure the Database Connection

Open the file `config.properties` in the project root and fill in your local MySQL credentials:

```properties
# Hospital Management System — Database Configuration
dbClassName=com.mysql.cj.jdbc.Driver
connection=jdbc:mysql://127.0.0.1/
user=root
password=your_mysql_password_here
database=HMS
```

> **Important:** Replace `your_mysql_password_here` with your actual MySQL root (or user) password.
> If you use a different MySQL username, update the `user` field as well.

---

### ✅ Step 4 — Build and Run the Application

Open your terminal in the project root folder and run the following commands one by one:

**1. Download all Maven dependencies:**
```bash
mvn dependency:resolve
```

**2. Build the project:**
```bash
mvn clean install
```

**3. Run the application:**
```bash
mvn javafx:run
```

The login window should now open on your screen. 🎉

---

## 🔐 Authentication

Since this is an academic/demo project, user credentials are stored in **plain text** in the database (no hashing or encryption is applied).

To view all existing user accounts and their passwords, run this SQL query:

```sql
USE HMS;
SELECT * FROM sys_user;
```

You will see usernames and passwords for all six roles listed above. Use any of them to log in.

---

## 🖼️ Application Screenshots

![Application Screenshots](./screenshots/screenshots.png)

---

## 🐛 Bugs Found & Fixed

Below is a list of known bugs that were identified during development and have been resolved.

---

### 🔧 Bug #1 — Wrong JDBC Driver Class for MySQL

**Problem:**
The original `config.properties` used the MariaDB JDBC driver class:
```properties
dbClassName=org.mariadb.jdbc.Driver
```
When connecting to a **standard MySQL** server, this caused a `ClassNotFoundException` or silent connection failures because the MariaDB client is not always compatible with all MySQL 8.x features.

**Fix:**
Replaced the MariaDB JDBC dependency in `pom.xml` with the official **MySQL Connector/J 8.0.33** and updated the driver class in `config.properties`:
```properties
dbClassName=com.mysql.cj.jdbc.Driver
```

---

### 🔧 Bug #2 — Outdated MariaDB Dependency in pom.xml

**Problem:**
`pom.xml` listed `mariadb-java-client` version `1.1.7` (released in 2014) as the database driver. This ancient version is incompatible with modern MySQL 8.x servers and does not support the `caching_sha2_password` authentication plugin used by default in MySQL 8+.

**Fix:**
Replaced with the official, up-to-date MySQL Connector/J in `pom.xml`:
```xml
<groupId>com.mysql</groupId>
<artifactId>mysql-connector-j</artifactId>
<version>8.0.33</version>
```

---

### 🔧 Bug #3 — Hardcoded Database Credentials in Source Code

**Problem:**
Some database connection parameters were partially hardcoded in source files, making it difficult for new developers to configure their own local environment without modifying Java files directly.

**Fix:**
All connection parameters (`dbClassName`, `connection`, `user`, `password`, `database`) are now exclusively read from `config.properties` via the `SystemConfiguration` singleton class. Developers only need to edit `config.properties` — no Java file changes required.

---

### 🔧 Bug #4 — Application Crashes When config.properties Is Missing

**Problem:**
If `config.properties` was absent from the project root, the `SystemConfiguration` class threw a vague `RuntimeException` with the message *"Failed to load configuration file."* and gave no guidance to the developer about what was missing or where it should be placed.

**Fix:**
The `config.properties` file is now included in the project root with a complete, pre-filled template. The error message in `SystemConfiguration.java` also prints the expected file path so developers can immediately identify and resolve the issue.

---

### 🔧 Bug #5 — MySQL SSL Warning on Startup

**Problem:**
When connecting to a local MySQL 8.x server without SSL configured, the application console printed warnings like:
```
WARN: Establishing SSL connection without server's identity verification is not recommended.
```
This did not break the app but created confusing, noisy output during development.

**Fix:**
The official MySQL Connector/J 8.0.33 defaults to a safe non-strict SSL mode when connecting to `127.0.0.1`, which suppresses this warning for local development. If you still see the warning, append the following to your connection URL in `config.properties`:
```properties
connection=jdbc:mysql://127.0.0.1/?useSSL=false&allowPublicKeyRetrieval=true
```

---

## 📁 Project Structure

```
HealthPlus-master/
│
├── config.properties              ← Database configuration (edit this!)
├── pom.xml                        ← Maven build file
│
├── database/
│   └── hms_db.sql                 ← SQL dump to set up the database
│
├── screenshots/                   ← UI screenshots and diagrams
│
└── src/main/
    ├── java/
    │   ├── com/hms/hms_test_2/    ← Core application classes
    │   ├── Admin/                 ← Admin module controllers
    │   ├── Doctor/                ← Doctor module controllers
    │   ├── Receptionist/          ← Receptionist module controllers
    │   ├── Pharmacist/            ← Pharmacist module controllers
    │   ├── Cashier/               ← Cashier module controllers
    │   └── LabAssistant/          ← Lab assistant module controllers
    └── resources/
        ├── fxml/                  ← JavaFX UI layout files
        ├── styles/                ← CSS stylesheets
        └── imgs/                  ← Application images and icons
```

---

## 🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "Add: your feature description"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Open a Pull Request describing your changes

---

## 📄 License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](./LICENSE) file for full details.

---

> **Note:** This project is intended for educational and demonstration purposes. It is not production-ready — passwords are stored in plain text and no encryption or security hardening has been applied.
