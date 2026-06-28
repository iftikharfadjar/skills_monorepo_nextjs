## 1. Product Overview
A web-based Running Event Ticket Registration System with contestant and admin roles.
It supports registration, payment (Midtrans), QR/barcode issuance, email confirmation, and check-in scanning.

## 2. Core Features

### 2.1 User Roles
| Role | Registration Method | Core Permissions |
|------|---------------------|------------------|
| Contestant | Google OAuth, Email + Password | Manage profile, browse events, register, pay, view history, receive QR/barcode, check-in status |
| Admin | Email + Password (role-gated) | Manage events and categories, open/close registration, view analytics, export CSV, generate event QR, scan and check-in |

### 2.2 Feature Modules
1. **Authentication**
   - Google OAuth login
   - Email/password signup + login
2. **Contestant Profile**
   - Profile completion: full name, phone, DOB, t-shirt size, emergency contact
3. **Events Browsing & Registration**
   - Active event listing
   - Event detail with ticket categories (5K/10K/21K) and remaining quota
   - Create registration
4. **Checkout & Payment**
   - Midtrans Snap redirect / popup flow
   - Payment status tracking (pending/paid/failed/expired)
5. **Ticket Delivery**
   - Unique QR code and barcode generation per paid registration
   - Confirmation email with QR + barcode
6. **Contestant Dashboard**
   - Registration history
   - Payment status and ticket display
7. **Admin Event Management**
   - Create event (name/date/location/description)
   - Create/update ticket categories (price/quota)
   - Open/close registration
8. **Admin Analytics**
   - Paid vs unpaid breakdown
   - Per-category quota usage
9. **Admin Export**
   - Export contestants/registrations as CSV (filtered by event)
10. **Admin QR Generation**
   - QR image that links to event registration page
11. **Check-in Scanning**
   - Scan QR/barcode and mark registration checked-in
   - Prevent double check-in

### 2.3 Page Details
| Page Name | Module Name | Feature Description |
|-----------|-------------|---------------------|
| / | Landing | Product overview, primary CTA to browse events/login, trust indicators |
| /auth/sign-in | Sign In | Google OAuth sign-in, email/password login |
| /auth/sign-up | Sign Up | Email/password registration |
| /events | Events List | Show active/open events; search/sort; event cards |
| /events/[eventId] | Event Details | Event info + ticket category table; remaining quota; register CTA |
| /checkout/[registrationId] | Checkout | Show summary and payment button; start Midtrans payment |
| /dashboard | Contestant Dashboard | Registrations table, status badges, ticket actions (view QR/barcode) |
| /dashboard/profile | Profile | Edit required fields; validation; completeness indicator |
| /admin | Admin Overview | Guarded admin area entry; quick stats; navigation |
| /admin/events | Events | List/create events; open/close; manage categories |
| /admin/events/[eventId] | Event Manage | Event edit; category edit; analytics; export CSV; event QR generation |
| /admin/check-in | Check-in Scanner | Camera scanner UI; manual code input; check-in results |

## 3. Core Process

### Contestant Registration & Payment Flow
1. User signs in.
2. User completes required profile fields.
3. User selects an active event and ticket category.
4. System creates a registration with paymentStatus = PENDING.
5. User initiates Midtrans payment; Midtrans sends asynchronous notifications.
6. On PAID status: system generates QR and barcode; sends confirmation email.
7. User views ticket on dashboard.

```mermaid
flowchart TD
  A["Sign in"] --> B["Complete profile"]
  B --> C["Browse active events"]
  C --> D["Select ticket category"]
  D --> E["Create registration (PENDING)"]
  E --> F["Initiate Midtrans payment"]
  F --> G["Midtrans webhook notification"]
  G --> H{"Payment status?"}
  H -->| "PAID" | I["Generate QR + barcode"]
  I --> J["Send confirmation email"]
  J --> K["Ticket visible on dashboard"]
  H -->| "FAILED/EXPIRED" | L["Show failure; allow retry"]
```

### Admin Event Management Flow
1. Admin signs in.
2. Admin creates event and categories.
3. Admin opens registration.
4. During event day: admin scans QR/barcode to check-in.

```mermaid
flowchart TD
  A["Admin sign in"] --> B["Create event"]
  B --> C["Add ticket categories"]
  C --> D["Open registration"]
  D --> E["Monitor dashboard stats"]
  E --> F["Export CSV"]
  D --> G["Generate event QR link"]
  D --> H["Check-in day scan"]
  H --> I{"Already checked-in?"}
  I -->| "No" | J["Mark checked-in"]
  I -->| "Yes" | K["Reject duplicate check-in"]
```

## 4. User Interface Design

### 4.1 Design Style
- Primary colors: dark slate base with neon-lime accent and warm off-white surfaces
- Button style: rounded, high-contrast, subtle glow on primary actions
- Typography: distinctive display font for headings + clean sans-serif for body
- Layout style: desktop-first with a left-anchored navigation for admin and top navigation for public/contestant
- Icon style: simple line icons

### 4.2 Page Design Overview
| Page Name | Module Name | UI Elements |
|-----------|-------------|-------------|
| /events | Events grid | Event cards, status chips (OPEN/CLOSED), date/location blocks, animated hover |
| /events/[id] | Ticket table | Category rows, price formatting, quota remaining progress bar |
| /checkout/[id] | Summary | Breakdown card, secure payment banner, pay button |
| /dashboard | History table | Status badges, ticket modal with QR + barcode, copy-to-clipboard |
| /admin/events/[id] | Analytics | KPI tiles, category usage bars, export + QR actions |
| /admin/check-in | Scanner | Camera preview, scan result toast, manual input fallback |

### 4.3 Responsiveness
- Desktop-first layouts; mobile adapts to stacked cards and simplified nav
- Touch-friendly tap targets and bottom sheet ticket viewer on mobile
