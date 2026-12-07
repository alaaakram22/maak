# Maak (معاك) – Caregiving Services Platform

**Maak** is a web-based caregiving platform designed to connect individuals and families with qualified caregivers who provide assistance and support for elderly people and individuals who need daily care.

The platform simplifies the process of finding caregivers, exploring their profiles, booking caregiving services, and communicating with caregivers through one centralized system.

The project focuses on making caregiving services more accessible, organized, and convenient while providing a reliable experience for both customers and caregivers.

---

## Key Features

### 1. User Management & Authentication
- User registration and login.
- Role-based access control.
- Three user roles: Customer, Caregiver, and Administrator.
- Separate experiences and permissions based on user roles.

### 2. Customer Features
- Create and manage customer profiles.
- Add personal and medical information.
- Browse available caregiver profiles.
- View caregiver details, experience, skills, and hourly rates.
- Book caregiving services.
- Choose between different booking plans.
- Track booking status and payment status.
- Communicate through the messaging system.

### 3. Caregiver Features
- Create and manage caregiver profiles.
- Provide professional experience and skills.
- Add hourly rates and relevant medical backgrounds.
- Manage caregiver availability and account status.
- Receive and manage customer bookings.
- Maintain professional profiles for customers to review.

### 4. Booking Management
- Book caregiving services through different plans:
  - Individual sessions.
  - Weekly subscriptions.
  - Monthly subscriptions.
- Manage booking requests and their statuses.
- Track payment statuses.
- Associate customers with their selected caregivers.

### 5. Admin Dashboard
- Centralized administration panel.
- Manage customers and caregivers.
- Review and manage caregiver accounts.
- Manage bookings and booking statuses.
- Monitor platform activities.
- Manage the platform through a dedicated administrative interface.

### 6. Communication & Reviews
- Messaging functionality for communication.
- Customer feedback and caregiver ratings.
- Caregiver profiles displaying relevant information.

### 7. Multilingual Interface
- Arabic and English language support.
- Right-to-left (RTL) layout for Arabic.
- Left-to-right (LTR) layout for English.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| PHP 8.1+ | Backend development |
| Laravel 10 | Backend framework |
| MySQL | Database management |
| Laravel Jetstream | Authentication and user management |
| Livewire 3 | Dynamic user interfaces |
| Blade | Frontend templating |
| JavaScript | Client-side functionality |
| Tailwind CSS | UI styling |
| Vite | Frontend asset bundling |
| HTML5 & CSS3 | Web structure and styling |

---

## System Architecture

Maak follows a role-based architecture with three main user types:

- **Customer:** Searches for caregivers and books services.
- **Caregiver:** Provides caregiving services and manages their professional profile and bookings.
- **Administrator:** Oversees users, caregivers, and platform operations.

The application uses Laravel's MVC architecture to organize business logic, database interactions, and presentation.

---

## Database Overview

The application uses MySQL to manage its main entities and their relationships.

Core database entities include:

- **Users:** Authentication, personal information, and user roles.
- **Caregivers:** Professional details, experience, skills, rates, and availability.
- **Customers:** Customer profiles and medical information.
- **Bookings:** Customer-caregiver relationships, booking plans, and statuses.
- **Messages:** Communication between users.

---

## Installation & Setup

Follow these steps to run Maak locally.

### Prerequisites

Make sure you have the following installed:

- PHP 8.1 or higher
- Composer
- Node.js and npm
- MySQL
- XAMPP or another local PHP development environment

### 1. Clone the Repository

```bash
git clone https://github.com/alaaakram22/maak.git
```

Navigate to the project directory:

```bash
cd maak
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

### 5. Configure the Database

Create a MySQL database named:

```sql
CREATE DATABASE maak;
```

Update your `.env` file with your database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=maak
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Run Database Migrations

```bash
php artisan migrate
```

If database seeders are configured and you want to populate sample data, run:

```bash
php artisan db:seed
```

### 7. Create the Storage Link

```bash
php artisan storage:link
```

### 8. Compile Frontend Assets

For development:

```bash
npm run dev
```

Or build production assets:

```bash
npm run build
```

### 9. Start the Laravel Development Server

```bash
php artisan serve
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

---

## Project Structure

```text
maak/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   ├── Models/
│   └── Providers/
│
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
│
├── public/
│   └── assets/
│
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
│
├── routes/
│   ├── web.php
│   └── api.php
│
├── storage/
├── tests/
│
├── .env.example
├── artisan
├── composer.json
├── package.json
└── README.md
```

---

## Future Improvements

Potential improvements for future versions include:

- Online payment gateway integration.
- Real-time notifications for booking updates.
- Advanced caregiver search and filtering.
- Enhanced booking and scheduling management.
- Additional reporting and analytics features.

---

## Author

**Alaa Akram**

GitHub: [@alaaakram22](https://github.com/alaaakram22)

---

## License

This project was developed as an academic graduation project.
