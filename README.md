# Coti Ai - AI Video Generation SaaS

A complete SaaS platform for generating videos using AI, featuring authentication, token-based payments, and a modern UI.

![Coti Ai](https://placehold.co/600x400?text=Coti+Ai+Preview)

## Features

- **User Authentication**: Secure Email/Password login with JWT and bcrypt.
- **Token System**: 
  - Free tier (5 tokens on sign up).
  - Premium packages via Stripe.
  - Usage tracking.
- **Video Generation**:
  - Mock integration with AI video model.
  - Queue simulation (Pending -> Processing -> Completed).
- **Dashboard**:
  - View token balance.
  - Generate videos.
  - Purchase history.
  - Video library.
- **Modern UI**: Dark mode, fully responsive, built with Tailwind CSS.

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Styling**: Tailwind CSS
- **Payments**: Stripe
- **Auth**: Custom JWT + Middleware

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL Database (Local or Cloud like Supabase/Neon)
- Stripe Account (for testing payments)

### 1. Clone & Install

```bash
git clone <repository-url>
cd coti-ai
npm install
```

### 2. Environment Configuration

Rename `.env.example` to `.env` and fill in your details:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/antigraviti?schema=public"
JWT_SECRET="your-super-secret-key"
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
API_BASE_URL="http://localhost:3000"
```

### 3. Database Setup

Initialize the database schema:

```bash
npx prisma generate
npx prisma db push
```

### 4. Run Locally

```bash
npm run dev
```

Visit `http://localhost:3000` to see the app.

## Project Structure

```
coti-ai/
├── src/
│   ├── app/                 # Next.js App Router pages & API routes
│   │   ├── (auth)/          # Login/Register pages
│   │   ├── api/             # Backend API (Auth, Video, Stripe)
│   │   ├── dashboard/       # User Dashboard
│   │   ├── layout.tsx       # Root layout
│   │   └── page.tsx         # Landing page
│   ├── components/          # React components (UI, Sidebar)
│   ├── lib/                 # Utilities (Prisma, Auth, Stripe)
│   └── middleware.ts        # Route protection
├── prisma/                  # Database schema
├── public/                  # Static assets
└── ...config files          # Tailwind, Next.js, TS configurations
```

## Deployment Guide

### Deployment Checklist

1. **Database**: Create a PostgreSQL instance on [Supabase](https://supabase.com) or [Neon](https://neon.tech). Get the connection string.
2. **Backend**: 
   - Since this uses Next.js API routes, the backend is serverless.
   - Deploying to **Vercel** is the easiest path.

### Deploy to Vercel

1. Push code to GitHub.
2. Import project in Vercel.
3. Add Environment Variables in Vercel Settings (copy from `.env`).
4. **Build Command**: `next build`
5. **Install Command**: `npm install`
6. Deploy!

### Deploy Database (Prisma)

After deploying, run the migrations against your production DB:

```bash
DATABASE_URL="your-production-db-url" npx prisma db push
```

## API Endpoints

- `POST /api/auth/register` - Create account
- `POST /api/auth/login` - Login
- `POST /api/video/generate` - Generate video (Auth required)
- `GET /api/user/me` - Get user profile
- `POST /api/stripe/checkout` - Create payment session

## Architecture

[Frontend (Next.js)] -> [API Routes (Node.js)] -> [Controller Logic]
                                      |
                                      v
                                [Prisma ORM]
                                      |
                                      v
                                [PostgreSQL]
