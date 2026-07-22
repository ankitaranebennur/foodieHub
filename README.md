# FoodieHub 🍔 - Online Food Ordering & Management System
<img width="1019" height="634" alt="Screenshot 2026-07-22 163626" src="https://github.com/user-attachments/assets/2fc0593c-47f7-4244-8603-37b07a20c71e" />


> **FoodieHub** is a clean, modern online food ordering and management web system featuring seamless menu browsing, interactive customer cart management, real-time order tracking, and a comprehensive administrator control panel.

---

## 🌟 Key Features

### 🛒 Customer Interface
* **Interactive Menu & Category Filtering:** Browse dishes across multiple categories (Burgers, Pizzas, Asian Fusion, Pasta, Desserts, Drinks) with real-time text search and price range filters.
* **Gourmet Item Details:** View detailed item information, preparation times, caloric counts, ratings, reviews, and submit custom preparation notes.
* **Cart & Seamless Checkout:** Live subtotal, tax, and delivery fee calculation with support for multiple payment options (Cash on Delivery, Credit/Debit Card, UPI, Net Banking).
* **Live Order Tracking:** Step-by-step visual order progression tracking (*Placed* ➔ *Confirmed* ➔ *Preparing* ➔ *Out for Delivery* ➔ *Delivered*).
* **User Profile & History:** View past orders, reorder favorite meals, and manage delivery addresses.

### 🛡️ Admin Dashboard & Management
* **Real-Time Analytics:** Track total revenue, order metrics, customer counts, and menu inventory totals.
* **Menu Management:** Add, edit, or remove food categories and menu items dynamically.
* **Order Status Controls:** Update order workflow states directly and send live updates to customers.
* **Customer Insights:** Monitor registered customers, order volume, and lifetime spend.

---

## 🛠️ Tech Stack & Architecture

FoodieHub is engineered as a hybrid stack containing both a **Node.js/TypeScript Express & React frontend/API** layer and a **Django (Python) & MySQL production backend architecture**:

* **Frontend:** React 19, TypeScript, Tailwind CSS v4, Lucide React Icons, Motion (Framer Motion)
* **API / Web Server:** Express.js, Node.js, `tsx`, Vite
* **Database & ORM:** JSON Data Store (Development Node server) & Django ORM with MySQL/PostgreSQL support
* **AI Capabilities:** Google Gemini API integration support (`@google/genai`)

---

## 📂 Project Structure

```text
├── server.ts                 # Express.js server & API routes
├── package.json              # Node dependencies and project scripts
├── src/
│   ├── types.ts              # Core TypeScript interfaces & types
│   ├── lib/
│   │   └── api.ts            # Client-side API fetch client
│   └── components/           # React UI components (Navbar, Cards, Modals)
└── django_project/           # Python Django Backend Source & Docs
    ├── foodiehub/
    │   ├── models.py         # Category, FoodItem, UserProfile, Cart, Order models
    │   ├── views.py          # Customer and Admin view controllers
    │   └── urls.py           # Django URL routing
    └── README.md             # Django & MySQL database deployment guide
