# 🍽️ IHRD College E-Canteen Management System

A modern, full-stack college canteen ordering platform inspired by Swiggy / Zomato.
Built for **IHRD College of Applied Science, Pazhayannur** — students can pre-order food from their phone and pick it up hot & ready, skipping the queue.

![tech](https://img.shields.io/badge/React-19-61DAFB) ![tech](https://img.shields.io/badge/FastAPI-0.110-009688) ![tech](https://img.shields.io/badge/MongoDB-Motor-47A248) ![tech](https://img.shields.io/badge/Tailwind-3.4-38BDF9)

---

## ✨ Features

### 👨‍🎓 Student
- Browse a fully-searchable menu with category & veg-only filters
- Veg / Non-Veg FSSAI style badges, ratings, prices, descriptions
- Add to cart, quantity controls, discount + GST auto-calc
- Checkout with pickup counter, pickup time & payment method (UPI / Cash / Card)
- Live order tracking timeline: Received → Preparing → Cooking → Ready → Completed
- Table reservation
- Personal dashboard: Current orders, Order History, Favourites, Wallet, Profile
- ₹500 welcome wallet credit on registration

### 🛡️ Admin
- KPI dashboard: Total Orders · Revenue · Today's Sales · Pending · Students · Menu Items · Reservations
- Full CRUD on menu items (add / edit / delete / veg toggle / price / rating / image)
- Order management with status updates
- Student management
- Reservation management
- Category management

---

## 🎨 Design

- **Colors**: Green (#22C55E) primary + Orange (#F59E0B) secondary on clean white
- **Font**: Poppins (body) + Fraunces (display)
- **Style**: Glassmorphism cards, soft shadows, pill-shaped buttons, subtle animations, FSSAI veg badges

---

## 🏗️ Tech Stack

| Layer      | Stack                                                          |
| ---------- | -------------------------------------------------------------- |
| Frontend   | React 19 · React Router 7 · Tailwind CSS · Shadcn/UI · sonner · lucide-react |
| Backend    | FastAPI · Motor (async MongoDB) · bcrypt · PyJWT               |
| Database   | MongoDB                                                        |
| Auth       | JWT Bearer tokens (7-day)                                      |
| Payments   | Simulated (UPI / Cash / Card) — ready to plug Stripe/Razorpay  |

---

## 🚀 Local Setup

### Prerequisites
- Node 20+ and Yarn
- Python 3.10+
- MongoDB running locally (or provide a MongoDB Atlas URL)

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/ihrd-ecanteen.git
cd ihrd-ecanteen
```

### 2. Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# .env is provided (dev keys). For prod, regenerate JWT_SECRET.
uvicorn server:app --reload --host 0.0.0.0 --port 8001
```

Backend seeds:
- Admin: `admin@canteen.edu` / `Admin@123`
- Student: `student@canteen.edu` / `Student@123`
- 20 sample food items + 7 categories

### 3. Frontend
```bash
cd ../frontend
yarn install

# Update frontend/.env with your local backend URL
# REACT_APP_BACKEND_URL=http://localhost:8001

yarn start
```

Open http://localhost:3000

---

## 🧭 Project Structure

```
.
├── backend/
│   ├── server.py            # All routes + auth + seed data
│   ├── requirements.txt
│   ├── tests/               # 31 pytest cases (100% pass)
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── api/client.js
│   │   ├── context/         # AuthContext + CartContext
│   │   ├── components/      # Navbar, Footer, FoodCard, ProtectedRoute
│   │   ├── pages/           # Home, Menu, Cart, Checkout, OrderTracking,
│   │   │                    # Reservation, Login, Register,
│   │   │                    # StudentDashboard, AdminDashboard
│   │   └── constants/testIds/index.js
│   ├── public/
│   │   └── ecanteen-qr.png  # Ready-to-print QR code
│   └── package.json
└── memory/
    ├── PRD.md               # Product requirements & roadmap
    └── test_credentials.md
```

---

## 🔐 API Endpoints (all prefixed with `/api`)

**Auth**: `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `POST /auth/forgot-password`
**Foods**: `GET /foods`, `GET /foods/{id}`, `POST /foods` *(admin)*, `PUT /foods/{id}` *(admin)*, `DELETE /foods/{id}` *(admin)*
**Categories**: `GET /categories`, `POST /categories` *(admin)*, `DELETE /categories/{id}` *(admin)*
**Orders**: `POST /orders`, `GET /orders/my`, `GET /orders/{id}`, `GET /orders` *(admin)*, `PATCH /orders/{id}/status` *(admin)*
**Reservations**: `POST /reservations`, `GET /reservations` *(admin)*
**Admin**: `GET /admin/stats`, `GET /students`

---

## 🧪 Testing

```bash
cd backend
pytest tests/ -v
```

All 31 backend tests pass (auth, foods, categories, orders, reservations, admin, stats).

---

## 📞 Contact

**IHRD College of Applied Science, Pazhayannur**
📍 Near Seminar Hall, IHRD College of Applied Science, Pazhayannur
📞 +91 85920 28569
✉️ ecanteen@ihrdpazhayannur.edu

**Working Hours**
- Mon – Fri: 8:00 AM – 5:00 PM
- Saturday: 8:00 AM – 1:00 PM
- Sunday: Closed

---

## 🛣️ Roadmap

- [ ] Real payment gateway integration (Stripe / Razorpay)
- [ ] Wallet debit at checkout + admin top-up
- [ ] Server-side price recomputation (anti-tampering)
- [ ] Push / email notifications on status change (Resend)
- [ ] QR code payment display on order tracking
- [ ] Combo deals / upsell module on cart page

---

## 📄 License

© 2026 IHRD College of Applied Science, Pazhayannur. All Rights Reserved.
# spm-learning-portal
