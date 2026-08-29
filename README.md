# Blood Donation Management System

A web-based Blood Donation Management System developed to simplify donor registration, blood request management, donor search, and administrative operations.

## 📌 Project Overview

The Blood Donation Management System provides a centralized platform for managing blood donors and recipients. It allows users to register, search for suitable donors, submit blood requests, and track request status, while administrators can manage users and blood requests through an admin dashboard.

## ✨ Key Features

- Donor and recipient registration
- User authentication and login
- Blood donor search
- Search by blood group and city
- Blood request submission
- Blood request status management
- Donor availability management
- Interactive donor/request map
- Recipient dashboard
- Admin dashboard
- User management
- Blood request management
- Secure password hashing
- MySQL database integration

## 🛠️ Technologies Used

- PHP
- MySQL
- HTML5
- CSS3
- JavaScript
- Bootstrap

## 💻 Technical Highlights

The system uses PHP and MySQL for backend and database operations. Prepared statements are used for database queries, while password verification and session management are implemented for user authentication.

### Example: Database Query & Authentication

```php
// Prepare query
$stmt = $conn->prepare(
    "SELECT id, name, email, password, role 
     FROM users 
     WHERE email = ?"
);

$stmt->bind_param("s", $email);
$stmt->execute();

$result = $stmt->get_result();

if ($result->num_rows == 1) {
    $user = $result->fetch_assoc();

    // Verify password
    if (password_verify($password, $user['password'])) {

        $_SESSION['user_id'] = $user['id'];
        $_SESSION['role'] = $user['role'];
        $_SESSION['user_name'] = $user['name'];
    }
}
```

> The complete source code is kept private. This snippet is included to demonstrate selected implementation practices.

## 📸 Screenshots

### Registration

![Registration](screenshots/01-registration.png)

### Login

![Login](screenshots/02-login.png)

### Admin Dashboard

![Admin Dashboard](screenshots/03-admin-dashboard.png)

### Users Map View

![Users Map View](screenshots/04-users-map-view.png)

### Users List

![Users List](screenshots/05-users-list.png)

### Blood Request List

![Blood Request List](screenshots/06-blood-request-list.png)

### Blood Donor List

![Blood Donor List](screenshots/04-blood-donor-list.png)

### User's Blood Request

![User's Blood Request](screenshots/07-user's-blood-request.png)

### User's Requests

![User's Requests](screenshots/08-user's-requests.png)

### Donor Dashboard

![Donor Dashboard](screenshots/09-donor-dashboard.png)

## 🔒 Source Code

The complete source code is kept private and is not included in this public repository.

This repository is provided as a portfolio showcase to demonstrate the project's functionality, interface, and development experience.

## 👩‍💻 Developer

**Hafiza Yusra Tariq**

BS Computer Science Graduate  
Full Stack Web Developer | AI/ML Enthusiast
