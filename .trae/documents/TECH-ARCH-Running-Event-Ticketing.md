## 1. Architecture Design

```mermaid
flowchart LR
  A["Next.js App Router UI"] --> B["BetterAuth.js"]
  A --> C["Next.js Route Handlers (API)"]
  C --> D["Service Layer (lib/*)"]
  D --> E["Prisma ORM"]
  E --> F["PostgreSQL"]
  C --> G["Midtrans (Snap + Webhook)"]
  C --> H["Email Provider (Nodemailer SMTP or Resend API)"]
  D --> I["QR/Barcode Generation (qrcode + JsBarcode)"]
```

## 2. Technology Description
- Frontend: Next.js (latest) App Router + React + TypeScript
- UI: Tailwind CSS + shadcn/ui components
- Backend: Next.js Route Handlers under `app/api/*`
- Auth: BetterAuth.js
  - Providers: Google OAuth + Credentials (email/password)
  - Session strategy: JWT
- Database: PostgreSQL with Drizzle 
- Payments: Midtrans Snap
  - Client-side token creation via API
  - Server-side webhook verification for status updates
- QR Code: `qrcode` pnpm package (data URL + PNG buffers)
- Barcode: `JsBarcode` (server-side generation via canvas)
- Email: Nodemailer (SMTP) or Resend (HTTP API)

## 3. Route Definitions
| Route | Purpose |
|-------|---------|
| / | Landing page |
| /auth/sign-in | Sign in |
| /auth/sign-up | Sign up |
| /events | List active events |
| /events/[eventId] | Event details + category selection |
| /checkout/[registrationId] | Checkout + payment initiation |
| /dashboard | Contestant registrations and ticket access |
| /dashboard/profile | Profile management |
| /admin | Admin overview |
| /admin/events | Admin event list/create |
| /admin/events/[eventId] | Admin event management + analytics |
| /admin/check-in | Admin check-in scanner |

## 4. API Definitions

### 4.1 Auth
- Handled by BetterAuth under `/api/auth/*` (route handlers adapter)

### 4.2 Events
**GET /api/events**
- Query: `status` optional (`OPEN`/`CLOSED`)
- Response:
  - `events: { id, name, date, location, status }[]`

**GET /api/events/[eventId]**
- Response:
  - `event: { ... }` including `ticketCategories: { id, name, price, quota, soldCount }[]`

### 4.3 Registrations
**POST /api/registrations**
- Body:
  - `ticketCategoryId: string`
- Response:
  - `registrationId: string`

**GET /api/me/registrations**
- Response:
  - list of registrations with payment status and ticket data

### 4.4 Payments (Midtrans)
**POST /api/payments/midtrans/token**
- Body:
  - `registrationId: string`
- Response:
  - `snapToken: string`

**POST /api/payments/midtrans/webhook**
- Body: Midtrans notification payload
- Behavior:
  - Verify notification
  - Update Payment + Registration.paymentStatus
  - On paid: generate QR and barcode, email ticket

### 4.5 Admin
**POST /api/admin/events**
- Body:
  - `name, date, location, description`
  - `ticketCategories: { name, price, quota }[]`

**PATCH /api/admin/events/[eventId]**
- Update event fields including status OPEN/CLOSED

**GET /api/admin/events/[eventId]/stats**
- Response:
  - totals + per-category usage

**GET /api/admin/events/[eventId]/export**
- Response:
  - CSV file download

**POST /api/admin/check-in**
- Body:
  - `code: string` (QR or barcode)
- Response:
  - checked-in result + contestant info

## 5. Server Architecture Diagram

```mermaid
flowchart TD
  A["Route Handler"] --> B["Auth Guard"]
  B --> C["Service"]
  C --> D["Repository (Prisma)"]
  D --> E["PostgreSQL"]
  C --> F["External Integration"]
  F --> G["Midtrans"]
  F --> H["Email Provider"]
```

## 6. Data Model

### 6.1 Data Model Definition
```mermaid
erDiagram
  USER ||--o{ REGISTRATION : "has"
  EVENT ||--o{ TICKET_CATEGORY : "has"
  TICKET_CATEGORY ||--o{ REGISTRATION : "has"
  REGISTRATION ||--o{ PAYMENT : "has"
  USER ||--o{ EVENT : "creates"

  USER {
    string id
    string email
    string role
    string passwordHash
    string fullName
    string phoneNumber
    date dateOfBirth
    string tshirtSize
    string emergencyContactName
    string emergencyContactPhone
  }

  EVENT {
    string id
    string name
    datetime date
    string location
    string description
    string status
    string createdById
  }

  TICKET_CATEGORY {
    string id
    string eventId
    string name
    int price
    int quota
  }

  REGISTRATION {
    string id
    string userId
    string ticketCategoryId
    string paymentStatus
    string qrCode
    string barcode
    bool checkedIn
    datetime createdAt
  }

  PAYMENT {
    string id
    string registrationId
    int amount
    string provider
    string transactionId
    string status
    datetime createdAt
  }
```

### 6.2 Data Definition Language
Prisma will generate migrations for:
- Indexes:
  - `User.email` unique
  - `TicketCategory(eventId, name)` unique
  - `Registration(userId, ticketCategoryId)` optional unique if enforcing one-per-category
  - `Payment.transactionId` unique (provider-scoped if needed)
- Foreign keys:
  - `Event.createdById -> User.id`
  - `TicketCategory.eventId -> Event.id`
  - `Registration.userId -> User.id`
  - `Registration.ticketCategoryId -> TicketCategory.id`
  - `Payment.registrationId -> Registration.id`
