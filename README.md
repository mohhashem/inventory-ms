# Inventory Management System

A full-stack, production-grade Inventory Management System built as a monorepo.

## Live Demo

**URL:** https://inventory-ms-web.vercel.app

| Role    | Email                 | Password    |
|---------|-----------------------|-------------|
| Admin   | admin@inventory.com   | Admin123!   |
| Manager | manager@inventory.com | Manager123! |
| Staff   | staff@inventory.com   | Staff123!   |

## Tech Stack

- **Frontend:** Next.js 14 (App Router), Tailwind CSS, shadcn/ui, TanStack Query, Zustand
- **Backend:** NestJS 10, Passport JWT, class-validator, class-transformer
- **Database:** PostgreSQL + Prisma ORM
- **Auth:** JWT access + refresh tokens (httpOnly cookies)
- **AI:** OpenAI GPT-4o-mini for inventory insights & restock suggestions
- **Deployed:** Vercel (frontend) + Render (backend) + Neon (database)

## Features

- Inventory CRUD: add, edit, delete items (name, quantity, SKU, category, supplier, location)
- Status tracking: In Stock, Low Stock, Ordered, Discontinued
- Auto status update when quantity changes (below minQuantity → Low Stock)
- Role-based access control: Admin, Manager, Staff
- AI-powered inventory analysis and restock recommendations
- AI category suggestion when creating items
- Bulk status update for multiple items
- Supplier management
- Audit log — full activity history tracked per user
- Dashboard with stats, stock breakdown, low stock alerts, recent activity

## Getting Started

### Prerequisites
- Node.js 20+
- Docker + Docker Compose
- npm 10+

### Setup

1. Clone and install dependencies:
```bash
git clone https://github.com/MdHashem33/inventory-ms.git
cd inventory-ms
npm install
```

2. Copy environment variables:
```bash
cp .env.example apps/api/.env
cp .env.example apps/web/.env.local
```
Edit both files with your actual values.

3. Start PostgreSQL:
```bash
docker-compose up -d
```

4. Push schema and seed:
```bash
npm run db:push
npm run db:seed
```

5. Start development servers:
```bash
npm run dev
```

- API: http://localhost:3001
- Web: http://localhost:3000
- Swagger Docs: http://localhost:3001/api/docs

## Project Structure

```
inventory-ms/
├── apps/
│   ├── api/     # NestJS backend (port 3001)
│   └── web/     # Next.js frontend (port 3000)
├── docker-compose.yml
└── package.json
```

## Role Permissions

| Feature           | Admin | Manager | Staff |
|-------------------|-------|---------|-------|
| View inventory    | ✓     | ✓       | ✓     |
| Add / Edit items  | ✓     | ✓       | ✗     |
| Delete items      | ✓     | ✗       | ✗     |
| Update quantity   | ✓     | ✓       | ✓     |
| Bulk status update| ✓     | ✓       | ✗     |
| Manage categories | ✓     | ✓       | ✗     |
| Manage suppliers  | ✓     | ✓       | ✗     |
| View audit log    | ✓     | ✓       | ✗     |
| Manage users      | ✓     | ✗       | ✗     |
| AI insights       | ✓     | ✓       | ✓     |
