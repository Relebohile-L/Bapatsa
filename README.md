# Bapatsa 🇱🇸

### A Digital Marketplace for Lesotho

Bapatsa is a digital marketplace application designed to connect buyers, sellers, and service providers across Lesotho. The platform provides a centralized space where users can discover products and services, browse listings by category and district, and connect with potential customers.

The goal is to make buying and selling more accessible, convenient, and inclusive by providing a locally focused digital marketplace.

---

## Project Overview

Bapatsa aims to provide a platform where individuals and businesses can:

- Buy and sell new and second-hand products.
- Advertise services and connect with potential customers.
- Discover products and services within their districts.
- Browse listings through organized categories.
- Upload photographs of products and services.
- Display prices in Lesotho Loti (LSL).
- Access a marketplace designed specifically for the Lesotho market.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT |
| Mobile Application | React Native |
| Mobile Development | Expo |
| API Testing | Postman |
| Version Control | Git and GitHub |

## Project Structure

```text
Bapatsa/
│
├── backend/
│   └── Api/
│       ├── Models/
│       ├── routes/
│       ├── services/
│       ├── extensions.py
│       └── app.py
│
├── database/
│   ├── schema/
│   ├── seeds/
│   └── changes/
│
├── mobile/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── screens/
│   │   └── services/
│   └── App.js
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Core Components

### 1. Backend API

The backend is developed using Flask and provides RESTful API endpoints for the mobile application.

Responsibilities include:

- User registration and authentication.
- Category management.
- District management.
- Marketplace listing management.
- Database operations and application logic.

### 2. Database

PostgreSQL is used as the primary database management system.

The database includes entities for:

- Accounts
- Categories
- Districts
- Listings
- Listing Images
- Listing Favourites

The application uses SQLAlchemy for database interactions.

### 3. Mobile Application

The mobile application is developed using React Native and Expo.

It provides the user interface through which buyers, sellers, and service providers interact with the marketplace.

## Getting Started

### Prerequisites

Ensure that you have the following installed:

- Python 3
- PostgreSQL
- Node.js and npm
- Expo CLI / Expo tooling
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Relebohile-L/Bapatsa.git
cd Bapatsa
```

### 2. Backend Setup

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure your environment variables and PostgreSQL database before starting the Flask application.

### 3. Mobile Application Setup

Navigate to the mobile directory:

```bash
cd mobile
```

Install dependencies:

```bash
npm install
```

Configure the API connection in your local environment.

Start the Expo development server:

```bash
npx expo start
```

You can use Expo Go on an Android device to test the application.

## Development Roadmap

The following features represent the planned development direction of Bapatsa:

- [x] Initial backend and database structure.
- [x] User authentication foundation.
- [x] Category management.
- [x] District management.
- [ ] Complete marketplace listing functionality.
- [ ] Listing image uploads.
- [ ] Product and service search.
- [ ] Listing favourites.
- [ ] Seller profiles.
- [ ] M-Pesa payment integration.
- [ ] Notifications and messaging.
- [ ] Application testing and deployment.

## Target Market

Bapatsa is designed for the Lesotho market, with a focus on making digital commerce accessible across the country's districts.

The platform aims to support individuals, small businesses, entrepreneurs, and service providers.

## Future Vision

The long-term vision for Bapatsa is to become a trusted digital marketplace in Lesotho, helping local businesses grow, connecting communities, and making it easier for people to discover and access products and services.

## Repository

GitHub: https://github.com/Relebohile-L/Bapatsa

## Author

**Relebohile Letsae**

Bapatsa – Connecting Buyers, Sellers and Services Across Lesotho.

---

*Developed with the vision of supporting local commerce and digital innovation in Lesotho.*
