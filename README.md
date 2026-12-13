# Showroom

**A car dealership web app: browse the lineup, fill a cart, and run the store from an admin dashboard.**

## Features

- Customer registration, login and password reset
- Product catalogue with stock levels
- Cart and checkout flow
- Customer dashboard and profile
- Admin dashboard for users, products and stock
- REST API for customers, products, orders, payments, shipments and vehicle inventory

## Tech stack

- **Backend:** Node.js, Express, Mongoose (MongoDB), EJS views
- **Frontend:** React (`my-react-app/`)

## Getting started

```bash
# API server
npm install
node app.js

# React frontend
cd my-react-app
npm install
npm start
```

Set your own MongoDB connection string in `app.js` before running.

## Project structure

```
app.js          Express server and API routes
models/         Mongoose models (customers, products, orders, payments, shipments, vehicles, inventory)
routes/         Public and private API and view routes
views/          EJS pages
my-react-app/   React storefront and dashboards
```
