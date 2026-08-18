# Eloria — Full-Stack E-Commerce Platform

Eloria is a full-stack e-commerce web application built independently to explore end-to-end online store functionality — from product discovery through checkout and payment.

**Live Demo:** https://eloriastore.vercel.app/

<!-- Add a screenshot or short GIF of the app here — this is the single highest-impact addition you can make to this README -->

## Features

- Product search and filtering
- Cart and wishlist functionality
- User authentication
- Stripe Checkout integration for secure payment processing and order confirmation
- Responsive UI across mobile and desktop
- Global state management with Zustand

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router) |
| Language | JavaScript |
| Styling | Tailwind CSS |
| Backend / Database | Supabase (PostgreSQL) |
| Payments | Stripe |
| State Management | Zustand |
| Deployment | Vercel |

## Getting Started

### Prerequisites

- Node.js 18+
- A Supabase project
- A Stripe account (test mode is fine for local development)

### Installation

```bash
git clone https://github.com/daniarachidd/Eloria.git
cd Eloria
npm install
```

### Environment Variables

Create a `.env.local` file in the project root with the following:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
```

<!-- Confirm this list matches your actual .env.local — add or remove variables as needed -->

### Run Locally

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

## Project Structure

<!-- Optional: add a short overview of key folders, e.g. /app, /components, /lib, /supabase -->

## Notes

This project was built as an independent, self-directed build to practice full-stack development with Next.js and Supabase — including authentication, payments, and state management in a production-style application.
