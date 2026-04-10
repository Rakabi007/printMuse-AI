# 🎨 Printify AI — Full-Stack AI-Powered Print-on-Demand Platform

> A production-grade MERN stack application that enables users to generate AI artwork from natural language prompts, customize designs on real product mockups using a live canvas editor, and sell custom-printed apparel through a complete e-commerce checkout flow powered by Stripe.

---

## Table of Contents

- [Key Features](#-key-features)
- [Architecture Overview](#-architecture-overview)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [API Reference](#-api-reference)
- [AI Pipeline](#-ai-pipeline)
- [Authentication System](#-authentication-system)
- [Payment & Order Flow](#-payment--order-flow)
- [Design Editor](#-design-editor)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Database Seeding](#-database-seeding)
- [Deployment](#-deployment)
- [Improvement Ideas](#-improvement-ideas)
- [Feature Roadmap](#-feature-roadmap)
- [License](#-license)
- [Support](#-support)

---

## 🗝️ Key Features

| Category | Feature |
|---|---|
| **Authentication** | Email/password + Google OAuth via Better Auth, session-based with custom cookie prefixing |
| **Product Catalog** | Categorized product listing (catalog & featured sections) with T-Shirt and Hoodie support |
| **Design Editor** | Fabric.js-powered canvas editor with drag & drop, custom controls (delete, rotate, scale) |
| **AI Art Generation** | Two-stage AI pipeline: Claude Opus 4.5 prompt engineering → Recraft V4 image generation |
| **Background Removal** | remove.bg API integration for transparent artwork overlays |
| **Dynamic Mockups** | Cloudinary on-the-fly image transformations to composite artwork onto product mockups |
| **Stripe Checkout** | Full Stripe Checkout Sessions with webhook-driven order lifecycle management |
| **Order Tracking** | Multi-status order pipeline: `pending → awaiting_shipment → shipped → fulfilled` |
| **Media Storage** | Cloudinary CDN for all artwork, mockup, and product imagery |
| **Responsive UI** | Sidebar navigation with collapsible state, mobile-aware layout, Shadcn/UI components |
| **Deployment** | Production SPA fallback serving, deployment-ready for Render |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT (React 19 + Vite 8)                 │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Auth UI  │  │ Product  │  │ Design Editor│  │ Checkout Flow │  │
│  │(BetterA.)│  │ Catalog  │  │ (Fabric.js)  │  │ (Stripe)      │  │
│  └────┬─────┘  └────┬─────┘  └──────┬───────┘  └───────┬───────┘  │
│       │              │               │                  │          │
│       └──────────────┴───────────────┴──────────────────┘          │
│                              │                                      │
│              Axios (withCredentials) + TanStack Query               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ HTTPS
┌──────────────────────────────┴──────────────────────────────────────┐
│                    BACKEND (Express 5 + TypeScript)                  │
│                                                                      │
│  ┌────────┐  ┌─────────────┐  ┌────────────┐  ┌──────────────────┐ │
│  │ Auth   │  │ Controllers │  │ Services   │  │ Webhooks         │ │
│  │(Better │  │ + Validators│  │ (Business  │  │ (Stripe Events)  │ │
│  │ Auth)  │  │ (Zod)       │  │  Logic)    │  │                  │ │
│  └───┬────┘  └──────┬──────┘  └─────┬──────┘  └────────┬─────────┘ │
│      │              │               │                   │           │
│      └──────────────┴───────────────┴───────────────────┘           │
│                              │                                       │
│                    Mongoose ODM + MongoDB                             │
└──────────────────────────────────────────────────────────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
   ┌─────┴──────┐     ┌───────┴───────┐    ┌────────┴────────┐
   │ Cloudinary │     │   Stripe      │    │ External AI     │
   │ (Media CDN)│     │ (Payments)    │    │ Claude + Recraft│
   │            │     │               │    │ + remove.bg     │
   └────────────┘     └───────────────┘    └─────────────────┘
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Node.js** | 18+ | JavaScript runtime |
| **Express** | 5.2.x | HTTP framework (latest v5 with native async error handling) |
| **TypeScript** | 5.9.x | Static typing for backend codebase |
| **Mongoose** | 8.23.x | MongoDB ODM with TypeScript generics |
| **Better Auth** | 1.5.x | Authentication (email/password + Google OAuth + JWT plugin) |
| **Stripe** | 20.4.x | Payment processing with Checkout Sessions |
| **Cloudinary** | 2.9.x | Image upload, storage, and on-the-fly transformations |
| **Zod** | 3.25.x | Runtime request validation with schema inference |
| **Vercel AI SDK** | 6.0.x | Unified interface for AI model calls (`generateText`, `generateImage`) |
| **Nodemon** | 3.1.x | Dev server with hot reload (`ts-node` execution) |

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | 19.2.x | UI library (latest with concurrent features) |
| **Vite** | 8.0 | Build tool and dev server |
| **TypeScript** | 5.9.x | Static typing for frontend codebase |
| **React Router DOM** | 7.13.x | Client-side routing with route guards |
| **TanStack Query** | 5.90.x | Server state management, caching, and data fetching |
| **Fabric.js** | 7.2.x | HTML5 canvas library for the design editor |
| **Tailwind CSS** | 4.2.x | Utility-first CSS (v4 with Vite plugin) |
| **Shadcn/UI (Radix)** | 1.4.x | Accessible component primitives (radix-nova style) |
| **Axios** | 1.13.x | HTTP client with credential forwarding |
| **Better Auth React** | — | Auth client hooks (`useSession`) |
| **Sonner** | 2.0.x | Toast notification system |
| **Lucide React** | 0.577.x | Icon library |

### External Services
| Service | Purpose |
|---|---|
| **MongoDB Atlas** | Cloud-hosted document database |
| **Cloudinary** | Image CDN + on-the-fly transformations for mockup compositing |
| **Stripe** | Payment processing + webhook-driven order management |
| **Anthropic (Claude Opus 4.5)** | AI prompt engineering — rewrites user ideas into optimized image generation prompts |
| **Recraft V4** | AI image generation — produces 1024×1024 artwork from engineered prompts |
| **remove.bg** | AI background removal — strips backgrounds for transparent overlay artwork |

---

## 📁 Project Structure

```
MERN-AI-Print-OnDemand-Platform/
├── backend/
│   ├── src/
│   │   ├── config/                   # Environment, DB, Cloudinary, Stripe, HTTP configs
│   │   │   ├── cloudinary.config.ts  # Cloudinary SDK initialization
│   │   │   ├── database.config.ts    # Mongoose connection handler
│   │   │   ├── env.config.ts         # Centralized env var access (15 variables)
│   │   │   ├── http.config.ts        # HTTP status code constants + types
│   │   │   └── stripe.config.ts      # Stripe client initialization (API v2026-02-25)
│   │   ├── controllers/              # Request handlers (thin layer → delegates to services)
│   │   │   ├── listing.controller.ts # Listing CRUD + artwork generation + mockup redirect
│   │   │   ├── order.controller.ts   # Order creation + user order retrieval
│   │   │   └── product.controller.ts # Product catalog + template retrieval
│   │   ├── lib/
│   │   │   └── auth.ts               # Better Auth configuration (Google, email, JWT, OpenAPI)
│   │   ├── middlewares/
│   │   │   ├── asyncHandler.middleware.ts  # Express async error wrapper
│   │   │   ├── auth.middleware.ts          # Session-based auth guard (requireAuth)
│   │   │   └── errorHandler.middleware.ts  # Global error handler (Zod, AppError, generic)
│   │   ├── models/                   # Mongoose schemas with TypeScript interfaces
│   │   │   ├── listing.model.ts      # User listings (artwork, placement, pricing, slug)
│   │   │   ├── order.model.ts        # Orders (status enum, shipping address, payment)
│   │   │   ├── product-color.model.ts # Color variants with mockup URLs per template
│   │   │   └── products.model.ts     # Product catalog (T-Shirt/Hoodie, printable area)
│   │   ├── routes/                   # Express route registration
│   │   │   ├── index.ts              # Route aggregator (/product, /listing, /order)
│   │   │   ├── listing.route.ts      # 5 endpoints (CRUD + generate + mockup)
│   │   │   ├── order.route.ts        # 2 endpoints (create + user orders)
│   │   │   ├── product.route.ts      # 2 endpoints (all + by ID)
│   │   │   └── webhook.route.ts      # Stripe webhook (raw body parsing)
│   │   ├── script/                   # Database seed scripts
│   │   │   ├── seed-product.ts       # Seeds 7 products (2 templates + 5 display)
│   │   │   └── seed-template-color.ts# Seeds color variants for templates
│   │   ├── services/                 # Core business logic (decoupled from HTTP)
│   │   │   ├── listing.service.ts    # Listing CRUD, Cloudinary upload, AI generation pipeline
│   │   │   ├── order.service.ts      # Order creation + Stripe Checkout Session
│   │   │   └── product.service.ts    # Product catalog + template resolution
│   │   ├── types/
│   │   │   └── express.d.ts          # Express Request augmentation (user, session)
│   │   ├── utils/
│   │   │   ├── app-error.ts          # Custom error hierarchy (AppError, 404, 400, 401, 500)
│   │   │   ├── bcrypt.ts             # Password hashing utilities
│   │   │   ├── get-env.ts            # Env variable accessor with fallback
│   │   │   └── prompt.ts             # AI system prompt for Recraft V4 prompt engineering
│   │   ├── validators/               # Zod schemas for request validation
│   │   │   ├── listing.validator.ts  # Listing creation, slug, mockup URL, artwork schemas
│   │   │   ├── order.validator.ts    # Order creation with shipping address schema
│   │   │   └── product.validator.ts  # Product ID parameter validation
│   │   ├── webhooks/
│   │   │   └── stripe.webhook.ts     # Stripe event handlers (checkout completed/expired)
│   │   └── index.ts                  # Express app entry point (CORS, auth, routes, SPA fallback)
│   ├── package.json
│   ├── tsconfig.json                 # ES2021 target, CommonJS modules, strict mode
│   └── nodemon.json                  # Dev server config (ts-node --files)
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/                   # 28 Shadcn/UI primitives (Radix-based)
│   │   │   ├── app-sidebar.tsx       # Navigation sidebar (Home, Listings, Orders, Settings)
│   │   │   ├── auth-provider.tsx     # Better Auth UI provider wrapper
│   │   │   ├── header.tsx            # Top navigation header
│   │   │   ├── logo.tsx              # Brand logo (collapsible state aware)
│   │   │   └── query-provider.tsx    # TanStack Query client provider
│   │   ├── context/
│   │   │   └── canvas-context.tsx    # Design editor state (canvas, listing data, artwork placement)
│   │   ├── hooks/
│   │   │   └── use-mobile.ts         # Mobile breakpoint detection hook
│   │   ├── layout/
│   │   │   └── app-layout.tsx        # Sidebar + header + outlet layout wrapper
│   │   ├── lib/
│   │   │   ├── api.ts                # Axios API client (7 endpoints, 120s timeout)
│   │   │   ├── auth-client.ts        # Better Auth React client initialization
│   │   │   ├── canvas-controls.ts    # Custom Fabric.js controls (delete, rotate, scale with SVG icons)
│   │   │   ├── env.ts                # Client-side Vite env variable access
│   │   │   └── utils.ts              # Utility functions (cn classname merger)
│   │   ├── pages/
│   │   │   ├── auth/                 # Sign-in, sign-up, forgot/reset password, sign-out
│   │   │   ├── design/               # Canvas editor page + components
│   │   │   │   ├── component/
│   │   │   │   │   ├── canvas-editor.tsx  # Fabric.js canvas with printable area overlay
│   │   │   │   │   └── editor-sidebar.tsx # AI prompt, color picker, pricing, publish controls
│   │   │   │   └── index.tsx              # Design page with template loading
│   │   │   ├── home/                 # Product catalog (featured + catalog grid)
│   │   │   ├── listings/             # User listings + public single-listing + thank-you page
│   │   │   │   ├── components/
│   │   │   │   │   └── checkout-dialog.tsx # Checkout form (shipping, size, color selection)
│   │   │   │   ├── index.tsx              # Authenticated user listings view
│   │   │   │   ├── single-listing.tsx     # Public listing storefront page
│   │   │   │   └── thank-you.tsx          # Post-checkout confirmation
│   │   │   ├── orders/               # Order management dashboard
│   │   │   └── settings/             # Account settings (Better Auth UI)
│   │   ├── routes/
│   │   │   ├── index.tsx             # React Router setup (protected, auth, public routes)
│   │   │   ├── route-guard.tsx       # Auth-based route protection with redirect logic
│   │   │   └── routes.ts            # Route definitions and path constants
│   │   ├── types/                    # TypeScript interfaces for API responses
│   │   │   ├── listing.ts
│   │   │   ├── order.ts
│   │   │   └── product.ts
│   │   ├── App.tsx                   # Root RouterProvider
│   │   ├── main.tsx                  # Entry point (StrictMode + createRoot)
│   │   └── index.css                 # Tailwind v4 base styles + CSS variables
│   ├── components.json              # Shadcn/UI config (radix-nova style, neutral base)
│   ├── vite.config.ts               # Vite config (React plugin, Tailwind v4 plugin, @ alias)
│   └── package.json
│
├── .gitignore
├── TECHWITHEMMA-LICENSE.md
└── README.md
```

---

## 🗃️ Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ LISTING : creates
    USER ||--o{ SESSION : has
    PRODUCT ||--o{ PRODUCT_COLOR : "has variants"
    PRODUCT ||--o{ LISTING : "used as template"
    LISTING ||--o{ ORDER : receives
    PRODUCT_COLOR ||--o{ ORDER : "selected color"
    LISTING }o--o{ PRODUCT_COLOR : "available colors"

    PRODUCT {
        ObjectId _id PK
        enum type "TSHIRT | HOODIE"
        boolean template
        enum section "catalog | featured"
        string name
        string body
        string displayUrl
        number basePrice "template only"
        string baseUrl "transparent mockup"
        array sizes "S M L XL 2XL"
        object printableArea "top left width height"
    }

    PRODUCT_COLOR {
        ObjectId _id PK
        ObjectId templateId FK
        string name
        string color "hex"
        string mockupUrl
    }

    LISTING {
        ObjectId _id PK
        string userId FK
        ObjectId templateId FK
        string slug "auto-generated, unique"
        string title
        string description
        number sellingPrice
        array colorIds FK
        string artworkUrl
        object artworkPlacement "top left width height refDisplayWidth"
    }

    ORDER {
        ObjectId _id PK
        ObjectId listingId FK
        ObjectId colorId FK
        enum size "S M L XL 2XL"
        string customerName
        string customerEmail
        number amount
        boolean isPaid
        enum status "pending | failed | awaiting_shipment | shipped | fulfilled"
        object shippingAddress "street city state postalCode country phoneNumber"
    }
```

### Key Design Decisions

- **Template Pattern**: Products marked `template: true` serve as design editor bases. Non-template products share the same `type` and resolve to the matching template when opened in the editor.
- **Slug Generation**: Listings auto-generate URL-friendly slugs via `slugify` with timestamp suffix on creation (`pre("save")` hook).
- **Artwork Placement**: Coordinates stored relative to the editor display width (`refDisplayWidth: 662px`), then scaled dynamically for different output resolutions.
- **Better Auth Tables**: `user`, `session`, `account`, and `verification` collections are managed by Better Auth's MongoDB adapter — no custom user model needed.

---

## 📡 API Reference

### Authentication (managed by Better Auth)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `ALL` | `/api/auth/*` | — | Better Auth handler (sign-in, sign-up, session, OAuth callbacks) |

### Products

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/product/all` | ✅ Required | Fetch all products (grouped by `catalog` and `featured` sections) |
| `GET` | `/api/product/:id` | ✅ Required | Fetch product by ID + resolve template + associated color variants |

### Listings

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/listing/create` | ✅ Required | Create listing (validates price ≥ basePrice, uploads artwork to Cloudinary) |
| `GET` | `/api/listing/all` | ✅ Required | Fetch all listings for the authenticated user (populated template + colors) |
| `GET` | `/api/listing/:slug` | ❌ Public | Fetch single listing by slug (public storefront view) |
| `GET` | `/api/listing/mockup/:slug/:colorName` | ❌ Public | 301 redirect to Cloudinary-composed mockup URL (1yr cache) |
| `POST` | `/api/listing/generate-artwork` | ✅ Required | AI artwork generation pipeline (Claude → Recraft → remove.bg → Cloudinary) |

### Orders

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/order/create` | ❌ Public | Create order + Stripe Checkout Session (returns session URL) |
| `GET` | `/api/order/user` | ✅ Required | Fetch all orders for listings owned by the authenticated user |

### Webhooks

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/webhook/stripe` | Stripe Sig | Handle `checkout.session.completed` and `checkout.session.expired` events |

### Health Check

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | ❌ Public | Server health check |

---

## 🤖 AI Pipeline

The artwork generation pipeline uses a **three-stage process**:

```
User Prompt
    │
    ▼
┌─────────────────────────────────────────────────┐
│ Stage 1: Prompt Engineering (Claude Opus 4.5)   │
│                                                  │
│ Takes the user's raw idea and rewrites it as a  │
│ precise, architectural prompt optimized for      │
│ Recraft V4. Follows a 7-line structure:          │
│ Style → Subject → Line Behavior → Surface →     │
│ Typography → Color System → Composition          │
│                                                  │
│ Key rules: White background always, no hex       │
│ codes, no generic keywords, enriches but         │
│ never replaces user's concept.                   │
└──────────────────────┬──────────────────────────┘
                       │ Optimized prompt
                       ▼
┌─────────────────────────────────────────────────┐
│ Stage 2: Image Generation (Recraft V4)          │
│                                                  │
│ Generates a 1024×1024 image from the             │
│ engineered prompt. Output → uploaded to           │
│ Cloudinary as intermediate asset.                 │
└──────────────────────┬──────────────────────────┘
                       │ Image URL
                       ▼
┌─────────────────────────────────────────────────┐
│ Stage 3: Background Removal (remove.bg API)     │
│                                                  │
│ Strips background from generated artwork for     │
│ clean transparent overlay. Final transparent     │
│ PNG uploaded to Cloudinary.                      │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
              Final Artwork URL (transparent PNG on Cloudinary)
```

### Style-Aware Prompt Engineering

The system prompt includes contextual style guides that adapt based on the user's concept:

| Detected Theme | Applied Style |
|---|---|
| Street / graffiti / hip-hop | Spray paint texture, wildstyle lettering |
| Dark / gothic / punk | Heavy ink, blackletter, underground press |
| Retro / heritage | Distressed texture, aged badge, worn ink |
| Comics / action | Bold cel-shaded outlines, pop art energy |
| 90s / bootleg | Photocopy grain, halftone, degraded xerox |
| Character / mascot | Expressive silhouette, graphic personality |
| Minimal / clean | Flat shapes, bold silhouette, negative space |

---

## 🔐 Authentication System

Built on **Better Auth** with server-side session management:

- **Providers**: Email/password (min 6 chars, bcrypt hashing) + Google OAuth
- **Session Cookies**: Custom prefixed (`printify-ai`) with named session token (`printify_session_token`)
- **Database Adapter**: MongoDB via `better-auth/adapters/mongodb` using the active Mongoose connection
- **Plugins**: OpenAPI (API documentation) + JWT (token-based auth support)
- **Frontend**: `better-auth/react` client with `@daveyplate/better-auth-ui` components for pre-built auth forms
- **Route Protection**: `RouteGuard` component checks session state — redirects unauthenticated users to sign-in, authenticated users away from auth pages
- **Middleware**: `requireAuth` middleware extracts session from request headers via `fromNodeHeaders`, attaches `user` and `session` to `req`

---

## 💳 Payment & Order Flow

```
Customer selects listing → Chooses color + size → Fills shipping info
    │
    ▼
POST /api/order/create
    │ Validates listing exists, color is valid
    │ Creates Order (status: pending, isPaid: false)
    │ Creates Stripe Checkout Session with order metadata
    │
    ▼
Redirect to Stripe Checkout (hosted page)
    │
    ├── ✅ Payment Succeeds
    │       │
    │       ▼
    │   Stripe sends webhook: checkout.session.completed
    │       │
    │       ▼
    │   POST /api/webhook/stripe
    │       │ Verifies signature
    │       │ Updates order: isPaid = true, status = awaiting_shipment
    │       │
    │       ▼
    │   Redirect to /thank-you?orderId=xxx
    │
    └── ❌ Session Expires
            │
            ▼
        Stripe sends webhook: checkout.session.expired
            │
            ▼
        Order updated: isPaid = false, status = failed
```

### Order Status Lifecycle

| Status | Description |
|---|---|
| `pending` | Order created, awaiting payment |
| `failed` | Stripe session expired or payment failed |
| `awaiting_shipment` | Payment confirmed, ready for fulfillment |
| `shipped` | Order has been shipped (manual update) |
| `fulfilled` | Order delivered (manual update) |

---

## 🎨 Design Editor

### Canvas Architecture

The design editor uses **Fabric.js 7.x** with a custom control system:

- **Canvas Context**: React Context (`CanvasProvider`) manages the Fabric.js canvas instance and listing state (selected colors, title, description, price, artwork URL, placement coordinates)
- **Printable Area**: Each product template defines a `printableArea` rectangle (top, left, width, height) that constrains where artwork can be placed
- **Custom Controls**: SVG-rendered controls replace Fabric.js defaults:
  - **Delete** (top-left): Removes selected object from canvas
  - **Rotate** (top-right): Rotation with snapping
  - **Scale** (bottom-right): Proportional scaling
- **Control Visibility**: All default Fabric.js corner/edge handles are hidden; only custom controls are shown

### Mockup Generation

Dynamic mockups are generated using **Cloudinary's URL-based transformations**:

1. Extract public IDs from artwork and mockup Cloudinary URLs
2. Calculate scale factor: `mockup_width (900px) / refDisplayWidth (662px)`
3. Compose a Cloudinary transformation URL that overlays the artwork onto the mockup using `gravity: north_west` positioning with scaled coordinates
4. Return as a **301 redirect** with `Cache-Control: public, max-age=31536000, immutable`

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18.0
- **npm** ≥ 9.0
- **MongoDB** (local or Atlas)
- **Cloudinary** account
- **Stripe** account
- **Google Cloud Console** project (for OAuth)
- **remove.bg** API key
- AI provider credentials (Anthropic + Recraft)

### Installation

```bash
# Clone the repository
git clone https://github.com/TechWithEmmaYT/MERN-AI-Print-OnDemand-Platform.git
cd MERN-AI-Print-OnDemand-Platform

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Running in Development

```bash
# Terminal 1 — Backend (runs on port 8000 by default)
cd backend
npm run dev

# Terminal 2 — Frontend (runs on port 5173 by default)
cd client
npm run dev
```

### Building for Production

```bash
# Build frontend
cd client
npm run build

# Build backend
cd ../backend
npm run build

# Start production server (serves both API + SPA)
npm start
```

> In production mode, the backend serves the client's `dist/` folder as static files and uses SPA fallback for all non-API routes.

---

## 🔑 Environment Variables

### Backend (`backend/.env`)

| Variable | Description | Example |
|---|---|---|
| `NODE_ENV` | Environment mode | `development` / `production` |
| `PORT` | Server port | `8000` |
| `BASE_URL` | Public-facing backend URL | `https://your-app.onrender.com` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/printify` |
| `BETTER_AUTH_SECRET` | Auth encryption secret | Random 32+ char string |
| `BETTER_AUTH_URL` | Backend base URL for auth | `http://localhost:8000` |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | From Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | From Google Cloud Console |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | `your-cloud-name` |
| `CLOUDINARY_API_KEY` | Cloudinary API key | `123456789012345` |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | `your-api-secret` |
| `REMOVE_BG_API_KEY` | remove.bg API key | `your-removebg-key` |
| `STRIPE_SECRET_KEY` | Stripe secret key | `sk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret | `whsec_...` |
| `FRONTEND_ORIGIN` | Frontend URL for CORS | `http://localhost:5173` |

### Frontend (`client/.env`)

| Variable | Description | Example |
|---|---|---|
| `VITE_API_URL` | Backend API base URL | `http://localhost:8000/api` |
| `VITE_FRONTEND_URL` | Frontend URL | `http://localhost:5173` |
| `VITE_BASE_API_URL` | Backend base URL (for auth) | `http://localhost:8000` |

---

## 🌱 Database Seeding

The project includes seed scripts to populate the database with initial product data:

```bash
cd backend

# Seed products (7 items — 2 templates + 5 display products)
npx ts-node src/script/seed-product.ts

# Seed template colors (color variants with mockup images)
npx ts-node src/script/seed-template-color.ts
```

> **⚠️ Warning**: Seed scripts call `deleteMany({})` before inserting — they are destructive and will clear existing product/color data.

### Seeded Products

| Type | Template | Section | Name |
|---|---|---|---|
| T-Shirt | ✅ Yes | Catalog | Classic Crew Neck T-Shirt ($22.99) |
| Hoodie | ✅ Yes | Catalog | Unisex Classic Pullover Hoodie ($39.99) |
| T-Shirt | ❌ No | Catalog | Women's Classic T-Shirt |
| T-Shirt | ❌ No | Featured | Relaxed Fit Basic T-Shirt |
| T-Shirt | ❌ No | Featured | Relaxed Fit T-Shirt |
| Hoodie | ❌ No | Featured | Soft Fleece Hoodie |
| Hoodie | ❌ No | Featured | Classic Pullover Hoodie |

---

## 🌐 Deployment

### Render (Recommended)

1. **Create a Web Service** on Render
2. **Build Command**: `cd client && npm install && npm run build && cd ../backend && npm install && npm run build`
3. **Start Command**: `cd backend && npm start`
4. **Environment Variables**: Add all backend env vars from the table above
5. Set `NODE_ENV=production`, `FRONTEND_ORIGIN` to your Render URL

### Stripe Webhook Setup

1. In Stripe Dashboard → Developers → Webhooks
2. Add endpoint: `https://your-domain.com/api/webhook/stripe`
3. Listen for events: `checkout.session.completed`, `checkout.session.expired`
4. Copy the signing secret to `STRIPE_WEBHOOK_SECRET`

---

## 💡 Improvement Ideas

### Code Quality & Architecture

| Area | Improvement | Impact |
|---|---|---|
| **Error Handling** | The listing service catches errors and re-throws generic `InternalServerException`, masking root causes. Preserve original errors or use error codes for debugging. | 🔴 High |
| **Input Validation** | Add request body size validation and rate limiting on AI generation endpoints to prevent abuse. | 🔴 High |
| **Service Layer** | `order.service.ts` creates orders before Stripe session — if session creation fails, orphaned orders remain. Use a transaction or create orders only after payment confirmation. | 🔴 High |
| **Type Safety** | Multiple `as any` casts in listing service (populated documents). Use Mongoose `PopulatedDoc` utility types or create populated interfaces. | 🟡 Medium |
| **Auth Middleware** | `requireAuth` doesn't use `asyncHandler` wrapper — unhandled promise rejections possible. Wrap or use Express 5's native async support consistently. | 🟡 Medium |
| **Error Handler** | Missing `return` before `formatZodError` in the error handler middleware — execution falls through to the generic 500 handler. | 🔴 High |
| **Seed Scripts** | Hardcoded Cloudinary URLs will break if the Cloudinary account changes. Move to environment variables or local asset uploads. | 🟡 Medium |
| **API Response Codes** | `getUserListingsController` and `getListingBySlugController` return `201 CREATED` for GET operations — should be `200 OK`. | 🟢 Low |
| **Testing** | No test suite exists. Add unit tests for services, integration tests for API routes, and E2E tests for key flows. | 🔴 High |
| **Logging** | Replace `console.log` with a structured logger (Winston/Pino) with log levels, request correlation IDs, and proper error serialization. | 🟡 Medium |

### Performance

| Area | Improvement | Impact |
|---|---|---|
| **Caching** | Add Redis caching for product catalog (rarely changes), listing slugs, and template lookups. | 🟡 Medium |
| **Database Queries** | `getUserOrdersService` does two queries (find listings → find orders). Use aggregation pipeline with `$lookup` instead. | 🟡 Medium |
| **Image Optimization** | Add WebP format fallback and responsive image sizes for product thumbnails. | 🟢 Low |
| **Bundle Splitting** | The Fabric.js library (~300KB) is imported on every route. Code-split the design editor with `React.lazy()`. | 🟡 Medium |

### Security

| Area | Improvement | Impact |
|---|---|---|
| **Rate Limiting** | No rate limiting on any endpoint. Add `express-rate-limit` globally and stricter limits on auth + AI endpoints. | 🔴 High |
| **CORS** | Frontend origin is a single configurable value. Support multiple origins for staging/preview environments. | 🟢 Low |
| **Helmet** | Add `helmet` middleware for security headers (CSP, HSTS, X-Frame-Options, etc.). | 🟡 Medium |
| **Webhook Security** | Stripe webhook handler should return 200 quickly and process asynchronously to avoid timeout issues. | 🟡 Medium |
| **Order Access** | `createOrderController` has no authentication — anyone can create orders. Consider adding CAPTCHA or session validation. | 🟡 Medium |

---

## 🗺️ Feature Roadmap

### Short-Term (Next Release)

- [ ] **Admin Dashboard** — Product and order management panel for store operators
- [ ] **Listing Editing** — Allow users to update title, description, and pricing after creation
- [ ] **Listing Deletion** — Soft-delete or archive listings with order dependency checks
- [ ] **Order Status Management** — Admin UI to transition orders through fulfillment stages
- [ ] **Email Notifications** — Order confirmation and shipping update emails via Resend/SendGrid
- [ ] **Error Boundary** — React error boundaries for graceful failure handling in the UI

### Medium-Term

- [ ] **Multi-Product Templates** — Expand beyond T-Shirts and Hoodies (mugs, posters, phone cases, tote bags)
- [ ] **Multiple Artwork Placements** — Support front, back, and sleeve artwork placement
- [ ] **Image Upload** — Allow users to upload their own artwork (not just AI-generated)
- [ ] **Bulk Orders** — Cart system with multiple items per checkout session
- [ ] **Inventory Management** — Track stock levels per size/color combination
- [ ] **Seller Analytics** — Revenue tracking, conversion rates, top-selling listings dashboard
- [ ] **Social Sharing** — Share listing pages on social media with OG meta tags
- [ ] **Wishlist** — Allow buyers to save listings for later

### Long-Term

- [ ] **Multi-Vendor Marketplace** — Enable multiple sellers on the platform with commission tracking
- [ ] **Print Provider Integration** — Connect to Printful/Printify APIs for automated order fulfillment
- [ ] **Internationalization (i18n)** — Multi-language support for global audiences
- [ ] **Multi-Currency** — Dynamic currency conversion and localized pricing
- [ ] **Subscription Plans** — Tiered seller plans with different AI generation limits and commission rates
- [ ] **AI Style Transfer** — Apply artistic styles to uploaded photos (not just generated art)
- [ ] **3D Mockup Viewer** — Interactive 3D product preview using Three.js
- [ ] **Real-Time Collaboration** — Multiple designers editing the same canvas simultaneously
- [ ] **Mobile App** — React Native companion app for managing listings and orders on-the-go

---

## 📄 License

> ### Commercial License Required
>
> This project is **Free for Personal Use**. A commercial license is **required** for any use of the code (in part or whole) for SaaS, client work, or production apps.
>
> 👉 **[Get Commercial License](https://techwithemma.gumroad.com/l/myihqv)**
> 👉 **[Read License Terms](https://github.com/TechWithEmmaYT/MERN-AI-Print-OnDemand-Platform/blob/main/TECHWITHEMMA-LICENSE.md)**

---

## ❤️ Support

If this project helps you, you can support the original creator's work:

* ☕ [Buy Me a Coffee](https://dub.sh/buy-me-coffee)
* 🎥 [Subscribe on YouTube](https://tinyurl.com/subcribe-to-techwithEmma)
* 🌟 Star this repository
* 🌐 [TechWithEmma Website](https://techwithemma.com)

---

## 📺 Watch the Full Build

> In this video, you'll build **Printify AI**, an AI-powered Print-on-Demand platform from scratch. Users can generate artwork from prompts, customize designs in a live editor, preview them on real mockups, and complete purchases with a full checkout system.

👉 [Watch the Full Tutorial](https://www.youtube.com/watch?v=YOUR_VIDEO_LINK)
