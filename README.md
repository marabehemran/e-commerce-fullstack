# Full-Stack E-Commerce

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat&logo=redux&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)

A full online store in Arabic: a shop for customers, and management pages for admins and managers.

I built this project while learning full-stack development. The backend was based on concepts and structure I learned during a Node.js course, then I continued developing it and added my own changes and features. For the frontend, I took a different approach by using Redux Toolkit, changing the project structure and UI, and connecting it with the backend APIs.

A video demo is available on [my LinkedIn profile](https://www.linkedin.com/in/emran-marabeh-233039402).

## Screenshots

| Home | Products and filters |
| --- | --- |
| ![Home](screenshots/home.jpg) | ![Products and filters](screenshots/products.jpg) |

| Cart | Order management |
| --- | --- |
| ![Cart](screenshots/cart.jpg) | ![Order management](screenshots/orders.jpg) |

## Features

**For customers**
- Search, filter, sort and page through products
- Cart, coupons, wishlist, reviews and saved addresses
- Checkout with Stripe in test mode
- Password reset with a code sent by email

**For admins and managers**
- Products, categories, subcategories and brands
- Orders, coupons and reviews
- User accounts (admin only)

## Project structure

```text
e-commerce-fullstack/
├── front-react/     React app
│   └── src/
│       ├── features/     Redux Toolkit slices
│       ├── Page/         Pages
│       ├── Components/   Interface components
│       └── Routes/       Protected routes
└── back-node/       REST API
    ├── controllers/
    ├── models/
    ├── routes/
    ├── middlewares/
    └── utils/            Validators, email, sample data
```

## Getting started

You need Node.js and a MongoDB database.

```bash
git clone https://github.com/marabehemran/e-commerce-fullstack.git
cd e-commerce-fullstack
```

**1. Backend**

Create `back-node/.env`:

```env
PORT=8000
NODE_ENV=development
BASE_URL=http://localhost:8000
DB_URI=
JWT_SECRET_KEY=
JWT_EXPIRE_TIME=
EMAIL_HOST=
EMAIL_PORT=
EMAIL_USER=
EMAIL_PASSWORD=
STRIPE_SECRET=
```

```bash
cd back-node
npm install
npm run seed:arabic   # optional: Arabic sample data, use an empty database
npx nodemon app.js
```

**2. Frontend** (in a second terminal)

```bash
cd front-react
npm install
npm run dev
```

The sample data includes an admin account: `admin@test.com` / `Test@1234`.

## API

All routes start with `/api/v1`.

| Area | Routes |
| --- | --- |
| Accounts | `/auth`, `/users`, `/addresses` |
| Catalogue | `/products`, `/categories`, `/subcategories`, `/brands`, `/reviews` |
| Shopping | `/cart`, `/wishlist`, `/coupons`, `/orders` |

## Author

**Emran Marabeh** · [GitHub](https://github.com/marabehemran) · [LinkedIn](https://www.linkedin.com/in/emran-marabeh-233039402)
