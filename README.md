# FreshKart – Full-Stack Grocery E-Commerce Application

FreshKart is a MERN grocery store where customers browse, search and order groceries, and a seller manages products and orders from a separate dashboard.

## Features and Functionality

### Customer
- Sign up, login and logout, with the session restored on reload
- Seven categories: Vegetables, Fruits, Drinks, Instant, Dairy, Bakery, Grains
- Product search and detail pages with related products
- Cart saved in MongoDB across sessions
- Saved delivery addresses
- Cash on Delivery checkout with the total recalculated on the server
- Order history

### Seller
- Separate protected login at `/seller`
- Add products with up to 4 images (Cloudinary)
- Toggle stock availability and remove products
- View and delete customer orders

## Technologies Used

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite 7, React Router DOM 7, Tailwind CSS 4, Axios, Formik, Yup, React Hot Toast |
| Backend | Node.js, Express 5, Mongoose 9, JWT, bcrypt, Cookie Parser, CORS, Multer |
| Database and media | MongoDB, Cloudinary |
| Deployment configuration | Vercel (separate client and server) |

## Application Architecture

```mermaid
flowchart LR
    A[React client] -->|Axios + HTTP-only cookie| B[Express REST API]
    B --> C[JWT middleware]
    C --> D[Controllers]
    D --> E[(MongoDB)]
    D --> F[Cloudinary]
```

```
client/src/     pages, components, context, assets
server/         routes, controllers, models, middlewares, configs
```

## Setup and Installation

Requirements: Node.js (a version supported by Vite 7: 20.19+ or 22.12+), a MongoDB database and a Cloudinary account.

```bash
git clone <your-repository-url>
cd <your-repository-folder>

cd server
npm install

cd ../client
npm install
```

Create `server/.env`:

```
MONGODB_URI=
SECRET_KEY=
SELLER_EMAIL=
SELLER_PASSWORD=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
NODE_ENV=development
PORT=8000
```

Create `client/.env`:

```
VITE_BACKEND_URL=http://localhost:8000
VITE_CURRENCY=₹
```

## Running the Application

Use two terminals, both starting from the project root.

```bash
# Terminal 1
cd server
npm run dev

# Terminal 2
cd client
npm run dev
```

- Customer store: http://localhost:5173
- Seller dashboard: http://localhost:5173/seller

## Screenshots / Demo

![Home page](screenshots/home.png)
![Product details](screenshots/product.png)
![Cart](screenshots/cart.png)

Live demo: https://freshkart-seven.vercel.app
Demo video: _add link_

## AI Development Experience with Code0

_[Write 3–4 sentences: how you used Code0, what helped, and what you had to check or fix yourself.]_

### Tasks where I used Code0

1. _[Task: what you asked, what Code0 produced, what you changed]_
2. _[Task]_
3. _[Task]_

## Current Limitations

- Cash on Delivery is the only payment method
- Order status cannot be updated by the seller
- The contact form does not send data to the backend
- No automated tests

## Future Enhancements

Online payments, order tracking, inventory counts, reviews and automated tests.
