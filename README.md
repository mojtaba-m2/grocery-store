# Grocery Store

A responsive grocery store web application built with Next.js, React, and TypeScript. This project provides a simple online shopping experience with product browsing, search, pagination, shopping cart management, discount codes, and order submission.

## Features

- Product Catalog: Browse available grocery products.
- Product Details: View individual product information, images, descriptions, and prices.
- Product Search: Search products by title.
- Pagination: Navigate through the product catalog.
- Shopping Cart: Add products, increase or decrease quantities, and remove items.
- Cart Persistence: Store shopping cart data in Local Storage.
- Price Calculation: Calculate subtotal, discount, and final price.
- Discount Codes: Validate and apply discount codes.
- Order Submission: Submit customer information and shopping cart items.
- Dashboard: Add new products to the product catalog.

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Axios
- React Paginate
- JSON Server

## Getting Started

### Prerequisites

- Node.js 20.9 or later
- npm

### Installation

1. Clone the repository:

git clone <your-repository-url>
cd grocery
2. Install dependencies:

npm install
3. Start JSON Server:

npx json-server@0.17.4 --watch src/data/db.json --port 8000
4. Start the Next.js development server:

npm run dev
5. Open http://localhost:3000 in your browser.

Note: JSON Server and the Next.js development server must both be running. The application currently uses http://localhost:8000 as its API base URL.

## Available Scripts

| Command | Description |
| --- | --- |
| npm run dev | Start the development server |
| npm run build | Build the application for production |
| npm run start | Start the production server |
| npm run lint | Run ESLint |

## API Resources

The local JSON Server database (src/data/db.json) includes:

| Endpoint | Description |
| --- | --- |
| /products | Retrieve and create products |
| /discounts | Retrieve discount codes |
| /orders | Submit customer orders |

## Notes

- JSON Server is used as a mock REST API for local development.
- Product, discount, and order data are managed through the local JSON Server database.
- A hosted API is required for the application to work with its current API requests in a public deployment.
- This project does not currently include a real payment gateway or user authentication.
