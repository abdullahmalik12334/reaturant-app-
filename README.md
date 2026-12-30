# 🍽️ CraveNest — Restaurant App (semester project & ALL assignments)

CraveNest is a restaurant application developed using React Native (Expo), Node.js, Express.js, and MongoDB. The application allows customers to explore food items, browse different food categories, manage their favorites, add items to their cart, and place food orders. It also includes table reservation functionality and a backend API for managing restaurant data.

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| Mobile App | React Native, Expo |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas / MongoDB Compass |
| ODM | Mongoose |
| Authentication | JWT (JSON Web Token) |
| Password Security | bcrypt |
| API Testing | Thunder Client |
| Development Tools | Visual Studio Code, macOS Terminal |

## ✨ Features

### 👤 Customer Features

- Customer registration and login
- JWT-based authentication
- Browse available food items
- Explore different food categories
- View food images, names, descriptions, and prices
- Search for food items
- Add and remove items from favorites
- Add and remove items from the cart
- Update food item quantities
- Calculate cart subtotal and total amount
- Place food orders
- Select available payment methods
- Make table reservations
- View and manage profile information
- Change the application theme
- Mobile-friendly user interface

### 👨‍🍳 Restaurant Management Features

- Manage restaurant food menu through backend APIs
- Store and retrieve food items from MongoDB
- Manage customer orders through implemented order APIs
- Manage table reservations through implemented reservation APIs
- Store customer accounts and profile information
- Manage food reviews through the review API



## 🗂️ Project Structure

```text
restaurant-app/
│
├── src/
│   └── app/
│       ├── index.tsx
│
├── CraveNest-Backend/
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Food.js
│   │   ├── Order.js
│   │   ├── Reservation.js
│   │   └── Review.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── foods.js
│   │   ├── orders.js
│   │   ├── reservations.js
│   │   └── reviews.js
│   │
│   ├── .env
│   ├── package.json
│   ├── seed.js
│   └── server.js
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Install Frontend Dependencies

Open the terminal in the project root directory:

cd "/Users/4star/restaurant-app"
npm install


### 2. Install Backend Dependencies

Open a terminal and navigate to the backend directory:

cd "/Users/4star/restaurant-app/CraveNest-Backend"
npm install


### 3. Configure Environment Variables

Create a `.env` file inside the `CraveNest-Backend` directory.


PORT=5001
MONGO_URI=your_mongodb_connection_string


Replace the placeholder values with your actual MongoDB connection string and a strong JWT secret.

**Important:** Never upload your `.env` file or database credentials to a public repository.

### 4. Start the Backend Server

Run the following command inside the `CraveNest-Backend` directory:


npm run dev

The backend runs at:

http://localhost:5001

Health check endpoint:

http://localhost:5001/api/health

Expected health check response:

{
  "success": true,
  "message": "CraveNest API is working"
}


### 5. Start the Expo App

Open a second terminal window:


cd "/Users/4star/restaurant-app"
npx expo start


Scan the QR code using Expo Go to run the application on your phone.

**Important:** When running the application on a physical phone, configure the frontend API URL to use your Mac's current local network IP address instead of `localhost`.

Example:


http://YOUR_MAC_IP:5001


Make sure your phone and Mac are connected to the same Wi-Fi network.

## 🗄️ Database

The application uses MongoDB to store and manage restaurant data.

The database supports:

- User accounts and authentication
- Food menu items
- Customer orders
- Table reservations
- Food and restaurant reviews

The backend uses Mongoose models to define and interact with database collections.

## 🚪 Login Credentials

Use registered accounts to log in to CraveNest.

| Role | Email | Password |
|---|---|---|
| Customer |  customer email |  password |
| Manager |   manager email |   password |

*These are placeholders, not pre-created demo accounts. Login will work only after the relevant accounts have been created and the backend authentication is configured.*

## 📡 API Endpoints

Base URL:

http://localhost:5001

### 🔑 Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/login` | Log in a user |

### 🍔 Food Menu

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/foods` | As configured | Retrieve food menu items |
| POST | `/api/foods` | Verify backend permissions | Create a food item, if implemented |
| PATCH | `/api/foods/:id` | Verify backend permissions | Update a food item, if implemented |
| DELETE | `/api/foods/:id` | Verify backend permissions | Delete a food item, if implemented |

### 🛒 Orders

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/orders` | As configured | Place a new order |
| GET | `/api/orders` | As configured | Retrieve orders, if implemented |
| Additional routes | `/api/orders` | As configured | Verify order history, cancellation, and status operations |

### 📅 Reservations

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/reservations` | As configured | Create a table reservation |
| GET | `/api/reservations` | As configured | Retrieve reservations, if implemented |
| Additional routes | `/api/reservations` | As configured | Verify table availability and cancellation operations |

### ⭐ Reviews

| Method | Endpoint | Access | Description |
|---|---|---|---|
| Available routes | `/api/reviews` | As configured | Review creation and retrieval, depending on implementation |

*The endpoints above reflect the known CraveNest backend route structure. Verify each HTTP method, access permission, and operation in its corresponding route file before treating this table as the final API specification.*

## 🧪 API Testing

The backend APIs can be tested using Postman or Thunder Client.

Suggested testing sequence:

1. Start the backend server.
2. Test `GET /api/health`.
3. Register a customer using `POST /api/auth/signup`.
4. Log in using `POST /api/auth/login`.
5. Verify the returned authentication token.
6. Retrieve food items using `GET /api/foods`.
7. Test food search and menu display in the mobile app.
8. Test adding items to favorites and the cart.
9. Test order creation and order history.
10. Test table reservation functionality.
11. Test review functionality.
12. Verify authentication and authorization for protected endpoints.

## 💳 Payment Information

Selecting a payment method does not itself process an online transaction. Integration with a supported payment gateway is required for real card, Easypaisa, or JazzCash payments. Cash on Delivery can be supported as a separate payment option.





# Assignment 3 – PandoraPortal

## Project Introduction

The third assignment focused on identifying a real-world business problem, proposing a digital solution, and developing a mobile application to solve that problem.

**PandoraPortal** is a mobile application developed to manage shops and members associated with a traders' association. It provides a centralized platform for shop information, membership applications, organization management, and administrative activities.

## Project Overview

PandoraPortal helps digitize the management of shops and association members. It allows users to register accounts and submit membership applications, while the Super Admin can manage organizations, review applications, and appoint association management.

## Main Features

- **User Authentication:** Secure registration and login.
- **Email Verification:** Email verification for user accounts.
- **Profile Management:** Manage personal profile information.
- **Profile Photo:** Upload, change, and remove profile pictures.
- **Organization Management:** Create and manage association records.
- **Membership Applications:** Submit applications with personal and shop details.
- **Application Review:** Approve or reject membership applications.
- **Management Appointment:** Assign or change the Head and Secretary.
- **Member Management:** Manage approved members and their roles.
- **Shop Information:** Maintain shop names, numbers, categories, and addresses.
- **Account Status:** Support active, suspended, and deactivated accounts.
- **Audit Logs:** Record important administrative activities.
- **Role-Based Access:** Manage access according to user roles.

## User Roles

- **Super Admin:** Manages organizations, applications, and management appointments.
- **Head / President:** Association leadership.
- **Secretary:** Handles assigned administrative responsibilities.
- **Treasurer:** Financial management responsibilities.
- **Committee Member:** Performs assigned committee duties.
- **Member:** Accesses available membership services.

## Technologies Used

### Frontend
- React Native
- Expo SDK 58
- TypeScript
- Expo Router

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT).


# 📌 Assignment 4 – International Freelancing Platforms

---

## 📖 Introduction

The purpose of this assignment was to explore international freelancing platforms and understand how professional profiles are created and managed. The assignment helped us learn how freelancers connect with clients and find online work opportunities.

---

## 🌐 Freelancing Platforms

The following four platforms were selected:

1. **GoLance** – [https://golance.com/](https://golance.com/)
2. **LinkedIn** – [https://www.linkedin.com/](https://www.linkedin.com/)
3. **Fiverr** – [https://www.fiverr.com/](https://www.fiverr.com/)
4. **Truelancer** – [https://www.freelancer.com/](https://www.freelancer.com/)       5.**Freelancer.com** – [https://www.freelancer.com/](https://www.freelancer.com/)
## 📝 Activities Performed

- Registered and explored freelancing platforms.
- Created professional accounts and profiles.
- Added educational and personal professional information.
- Added relevant technical skills, including Web Development and Mobile App Development.
- Explored available freelancing opportunities.
- Learned how freelancers connect with clients.
- Explored different platform features and services.
- Learned how to present professional skills online.



## 🔗 Professional Profile Links

- **GoLance:** 
- **LinkedIn:** [
- **Fiverr:** 
- **Truelancer:** 


##  Screenshots

Screenshots of the four freelancing profiles are included in this assignment as proof of account creation and profile setup.


## 🎯 Conclusion

This assignment helped me understand how international freelancing platforms work, how to create professional profiles, and how to explore online career opportunities in Web Development and Mobile Application Development.


