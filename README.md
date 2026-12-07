# WhatsApp Support CRM v24

### A WhatsApp-integrated customer support and ticket management platform

<p align="center">
  <strong>WhatsApp Support CRM</strong><br/>
  Intelligent Customer Communication · Ticket Management · Team Workflows
</p>

<p align="center">
  <a href="https://whatscrm-nwuyqsz9.manus.space/">Live Demonstration</a> ·
  <a href="https://github.com/lucylow/Freelancer---WhatsApp-Ticket-Tracking-Board">Source Repository</a> ·
  <a href="https://manus.im/share/file/30104349-71e5-465a-bb62-6f37782f6306">User Guide</a>
</p>

---

# 01. Project Overview

WhatsApp Support CRM is a web-based customer support and ticket management application designed to organize customer conversations into structured, manageable support tickets.

The platform provides a centralized workspace where support teams can review customer requests, track progress, manage priorities, maintain conversation history and organize support operations.

The application is designed around a three-stage Kanban workflow:

- NEW
- IN PROGRESS
- COMPLETED

The backend source integrates with the official Meta WhatsApp Cloud API architecture, allowing incoming WhatsApp messages to be processed into customer records and support tickets once the required business credentials and deployment infrastructure are configured.

The application combines a responsive React interface, a TypeScript backend, PostgreSQL persistence and an asynchronous webhook processing architecture.

**Project objectives:**

- Centralize customer support requests.
- Convert incoming WhatsApp messages into structured tickets.
- Maintain customer identity and conversation history.
- Provide visual ticket tracking.
- Support ticket assignment and team organization.
- Improve operational visibility.
- Provide secure, persistent customer records.
- Support self-hosted production deployment.

## Project Links

| Resource | Link |
|---|---|
| Live demonstration | https://whatscrm-nwuyqsz9.manus.space/ |
| GitHub repository | https://github.com/lucylow/Freelancer---WhatsApp-Ticket-Tracking-Board |
| User documentation | [WhatsApp CRM User Guide](https://manus.im/share/file/30104349-71e5-465a-bb62-6f37782f6306) |

---

# 02. Screenshots and User Interface

The application provides a CRM-oriented workspace for managing customer support operations.

The main interface is organized around ticket status, customer information and support activity.

### Main dashboard

The dashboard provides access to ticket management and customer support functionality.

### Ticket management

Tickets are organized into three workflow columns, allowing support staff to understand the current state of customer requests.

### Customer information

Ticket records contain customer identity information, contact details, original request information and associated conversation records.

### Demonstration environment

The published demonstration provides fictional sample customers and browser-based ticket interactions.

All demonstration records are clearly identified as sample data.

> Screenshots should be added to the repository under `docs/screenshots/` as the actual production interface is verified.

Suggested screenshot structure:

```text
docs/
└── screenshots/
    ├── dashboard.png
    ├── ticket-board.png
    ├── new-ticket.png
    ├── ticket-details.png
    ├── customer-record.png
    ├── in-progress.png
    ├── completed.png
    ├── conversation.png
    ├── analytics.png
    └── mobile-dashboard.png
```

---

# 03. System Architecture

The application uses a frontend/backend architecture.

The frontend handles the user interface, navigation and ticket interactions.

The backend provides authentication, business logic, database access, webhook processing and integration with Meta's WhatsApp Cloud API.

PostgreSQL provides persistent relational storage.

## Architecture diagram

```mermaid
flowchart TB
    User[Support Staff]
    Browser[React CRM Interface]
    API[Express 5 API]
    Auth[JWT Authentication]
    Tickets[Ticket Management]
    Staff[Staff and Team Management]
    Webhook[WhatsApp Webhook]
    Worker[Background Inbox Worker]
    DB[(PostgreSQL Database)]
    Meta[Meta WhatsApp Cloud API]

    User --> Browser
    Browser --> API
    API --> Auth
    API --> Tickets
    API --> Staff
    Meta --> Webhook
    Webhook --> Worker
    Worker --> DB
    Tickets --> DB
    Staff --> DB
    API --> Meta
```

## Main architectural components

| Component | Responsibility |
|---|---|
| React | User interface |
| Vite | Frontend development and build |
| TypeScript | Application type safety |
| Express 5 | Backend API |
| Prisma | Database access |
| PostgreSQL | Persistent storage |
| JWT | Authentication |
| Docker | Application deployment |
| Meta Cloud API | WhatsApp integration |

The system is designed as a single-organization CRM application.

---

# 04. Technology Stack

The project uses established web development technologies.

## Frontend

- React 19
- TypeScript
- Vite 6
- CSS
- @dnd-kit/core
- @dnd-kit/sortable
- @dnd-kit/utilities

React provides component-based UI development.

Vite provides the frontend development server and production build process.

The dnd-kit libraries support ticket movement across Kanban columns.

## Backend

- Node.js
- Express 5
- TypeScript
- Prisma ORM
- Zod validation
- JWT authentication
- bcryptjs
- Helmet
- CORS

## Database

- PostgreSQL
- Prisma migrations
- Relational data models
- Indexed ticket and customer queries

## Infrastructure

- Docker
- Docker Compose
- Environment-based configuration
- Production container deployment

---

# 05. Application Modules

The application is divided into functional modules.

| Module | Purpose |
|---|---|
| Dashboard | Ticket overview and metrics |
| Ticket Management | Create, edit and manage tickets |
| Kanban Board | Visual workflow management |
| Customer Management | Customer identity and contact records |
| Conversations | WhatsApp message history |
| Staff Management | Staff accounts and permissions |
| Team Management | Team organization |
| Ticket Notes | Internal staff communication |
| Audit History | Track ticket changes |
| Analytics API | Operational reporting |
| Webhook Processing | Receive WhatsApp events |
| Authentication | Secure access |

These modules are supported by the existing backend architecture. Not every module has a dedicated standalone frontend screen in the current v24 package.

---

# 06. Ticket Management System

The ticket management system is the central application feature.

A ticket represents a customer support request.

Each ticket contains:

- Unique ticket reference.
- Customer relationship.
- Subject.
- Request summary.
- Original message snapshot.
- Ticket status.
- Priority.
- Creation timestamp.
- Last updated timestamp.
- Optional assigned staff member.
- Optional team assignment.
- Labels.
- Optional due date.
- Associated messages.
- Internal notes.
- Status history.
- Audit events.

## Ticket workflow

```mermaid
stateDiagram-v2
    [*] --> NEW: Incoming customer request
    NEW --> IN_PROGRESS: Staff begins work
    IN_PROGRESS --> COMPLETED: Request resolved
    COMPLETED --> NEW: New request after completion
```

The application supports three ticket states:

| Status | Description |
|---|---|
| NEW | Newly received customer request |
| IN_PROGRESS | Request currently being handled |
| COMPLETED | Request marked as completed |

A subsequent inbound message after a completed ticket starts a new ticket according to the current application logic.

Ticket changes are persisted through the backend API when using the production CRM configuration.

---

# 07. Kanban Board Architecture

The Kanban board provides a visual representation of ticket progress.

Each ticket belongs to one of three workflow columns.

```mermaid
flowchart LR
    subgraph NEW
        A[New Ticket]
        B[New Ticket]
    end

    subgraph IN_PROGRESS
        C[Assigned Ticket]
        D[Active Request]
    end

    subgraph COMPLETED
        E[Resolved Ticket]
    end

    A -->|Drag and Drop| C
    C -->|Resolve| E
```

## Ticket interaction

The board supports:

- Drag-and-drop status changes.
- Explicit status selection.
- Ticket editing.
- Priority updates.
- Search.
- Ticket reference lookup.
- Customer lookup.
- Pagination.
- Status counts.

The application includes optimistic status updates with rollback and error feedback when a backend update fails.

## Ticket priority

Four priority levels are supported:

| Priority | Purpose |
|---|---|
| LOW | Routine request |
| NORMAL | Standard support |
| HIGH | Important request |
| URGENT | Immediate attention required |

---

# 08. Customer Data Model

Customer records are stored separately from ticket records.

This allows multiple support tickets to reference the same customer identity.

Customer identification is based on:

- Messaging provider.
- Business account identifier.
- WhatsApp sender identifier.

Phone numbers are optional because the provider sender identifier is the primary identity reference.

## Customer relationship diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ TICKET : creates
    TICKET ||--o{ MESSAGE : contains
    TICKET ||--o{ TICKET_NOTE : has
    TICKET ||--o{ TICKET_AUDIT_EVENT : records
    TICKET ||--o{ TICKET_STATUS_HISTORY : tracks

    CUSTOMER {
        string id
        string provider
        string accountId
        string senderId
        string name
        string phone
    }

    TICKET {
        string id
        string referenceNumber
        string customerId
        string subject
        string status
        string priority
        datetime createdAt
    }

    MESSAGE {
        string id
        string ticketId
        string direction
        string textBody
        datetime providerTimestamp
    }
```

## Data retention

The first inbound message is retained as an original text snapshot.

Subsequent messages are associated with the active ticket.

Customer and ticket records are stored in PostgreSQL when the production backend is configured.

---

# 09. WhatsApp Business API Integration

The backend contains an integration with Meta's WhatsApp Cloud API.

The integration is designed to receive incoming customer messages through webhooks.

## Integration requirements

The following external configuration is required:

- Meta Business Portfolio.
- WhatsApp Business Account.
- Registered WhatsApp phone number.
- Meta Developer Application.
- App secret.
- Webhook verification token.
- WhatsApp access token.
- Phone Number ID.
- Business Account ID.
- Public HTTPS webhook endpoint.

## Webhook endpoint

```text
GET  /api/webhook/whatsapp
POST /api/webhook/whatsapp
```

The GET request performs webhook verification.

The POST request receives message and delivery-status events.

The backend validates the `X-Hub-Signature-256` header using the Meta app secret and the exact raw request body.

Invalid signatures are rejected.

## Message processing sequence

```mermaid
sequenceDiagram
    participant Customer
    participant Meta
    participant API
    participant Inbox
    participant Worker
    participant Database

    Customer->>Meta: Sends WhatsApp message
    Meta->>API: POST webhook
    API->>API: Verify signature
    API->>Inbox: Store event
    API-->>Meta: HTTP 200
    Worker->>Inbox: Claim event
    Worker->>Database: Identify customer
    Worker->>Database: Create or update ticket
    Worker->>Inbox: Mark processed
```

The webhook uses durable event storage before acknowledging accepted events.

---

# 10. Webhook Reliability and Idempotency

Webhook processing is designed to handle repeated provider deliveries safely.

The system maintains a webhook event inbox.

Webhook events have the following states:

| State | Meaning |
|---|---|
| RECEIVED | Event stored |
| PROCESSING | Event claimed by worker |
| PROCESSED | Processing completed |
| FAILED | Processing exhausted its retry attempts |

## Reliability features

- Unique event deduplication keys.
- Database-backed event claims.
- Worker overlap protection.
- Stale claim recovery.
- Bounded retries.
- Processing error tracking.
- Provider message ID uniqueness.

## Processing architecture

```mermaid
flowchart TD
    A[Webhook Received] --> B{Valid Signature?}
    B -->|No| C[Reject Request]
    B -->|Yes| D[Deduplicate Event]
    D --> E{Already Stored?}
    E -->|Yes| F[Preserve Existing Event]
    E -->|No| G[Store RECEIVED]
    G --> H[Worker Claims Event]
    H --> I[Process Message]
    I --> J{Successful?}
    J -->|Yes| K[Mark PROCESSED]
    J -->|No| L[Retry]
    L --> M{Attempts Remaining?}
    M -->|Yes| H
    M -->|No| N[Mark FAILED]
```

This architecture reduces the risk of duplicate ticket creation caused by repeated webhook deliveries.

---

# 11. Authentication and Authorization

The backend uses JSON Web Tokens for authentication.

The login endpoint is:

```http
POST /api/auth/login
```

The response provides an authentication token and user role.

Authenticated API requests use:

```http
Authorization: Bearer YOUR_TOKEN
```

## Staff roles

The database supports four staff roles.

| Role | Access |
|---|---|
| ADMIN | Administrative management |
| SUPERVISOR | Team and operational management |
| AGENT | Ticket operations |
| VIEWER | Read-only access |

Ticket mutations are restricted to administrators, supervisors and agents.

Staff provisioning, role changes and account management are administrator-only.

Team creation and membership management are available to administrators and supervisors.

## Security controls

- Password hashing with bcryptjs.
- JWT-based authentication.
- Protected API routes.
- Login throttling.
- Server-side validation.
- Helmet security headers.
- No-store API responses.
- Restricted CORS configuration.
- Environment-based secrets.

JWT signing keys and passwords must never be committed to source control.

---

# 12. Staff and Team Management

The v24 database introduces persistent staff and team records.

The staff model includes:

- Email address.
- Display name.
- Password hash.
- Role.
- Account status.
- Creation timestamp.
- Updated timestamp.

Teams allow staff members to be organized into operational groups.

Tickets support optional assignment to:

- Individual staff members.
- Teams.

Team membership is represented through a relational join model.

## Team relationship

```mermaid
erDiagram
    USER ||--o{ TEAM_MEMBER : belongs
    TEAM ||--o{ TEAM_MEMBER : contains
    USER ||--o{ TICKET : assigned
    TEAM ||--o{ TICKET : receives

    USER {
        string id
        string email
        string name
        string role
        boolean active
    }

    TEAM {
        string id
        string name
    }

    TEAM_MEMBER {
        string id
        string teamId
        string userId
    }

    TICKET {
        string id
        string assignedUserId
        string teamId
    }
```

These capabilities are available in the backend API and database schema.

---

# 13. Internal Notes and Audit History

The application distinguishes internal staff notes from customer-facing WhatsApp messages.

Internal notes are not sent to customers.

Each note records:

- Ticket reference.
- Note body.
- Author.
- Creation timestamp.

## Audit history

Ticket audit events record operational changes.

The system supports audit records for ticket edits, status changes and note creation.

Ticket status history records previous and new status values, the actor and the timestamp.

This creates a traceable record of support activity.

```mermaid
flowchart TD
    A[Ticket Updated] --> B[Business Logic]
    B --> C[Update Ticket]
    B --> D[Create Audit Event]
    B --> E[Create Status History]
    B --> F[Create Internal Note]
    C --> G[(PostgreSQL)]
    D --> G
    E --> G
    F --> G
```

---

# 14. Analytics and Reporting API

The backend provides ticket metrics and analytics endpoints.

## Summary endpoint

```http
GET /api/tickets/metrics/summary
```

Provides current operational metrics including:

- Ticket status totals.
- Urgent open tickets.
- Overdue open tickets.

## Analytics endpoint

```http
GET /api/tickets/metrics/analytics
```

Provides rolling 30-day analytics.

Available information includes:

- Ticket volume.
- Resolution rate.
- First-response averages.
- Resolution averages.
- Daily activity buckets.
- Staff totals.

The analytics API is implemented in the backend.

Dedicated interactive analytics and rich chart screens are not yet included in the supplied v24 frontend.

---

# 15. REST API Reference

All application API endpoints use the `/api` prefix.

Except for public webhook and health endpoints, application requests require authentication.

## Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Authenticate user |

## Staff

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/staff/users` | List staff |
| POST | `/api/staff/users` | Create staff account |
| PATCH | `/api/staff/users/:id` | Update staff |
| GET | `/api/staff/teams` | List teams |
| POST | `/api/staff/teams` | Create team |
| POST | `/api/staff/teams/:id/members` | Add team member |
| DELETE | `/api/staff/teams/:id/members/:userId` | Remove member |

## Tickets

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tickets` | List tickets |
| GET | `/api/tickets/:id` | Get ticket details |
| PATCH | `/api/tickets/:id` | Edit ticket |
| PATCH | `/api/tickets/:id/status` | Update status |
| GET | `/api/tickets/:id/notes` | Get notes |
| POST | `/api/tickets/:id/notes` | Add internal note |
| POST | `/api/tickets/:id/replies` | Send WhatsApp text reply |
| GET | `/api/tickets/export.csv` | Export tickets |
| GET | `/api/tickets/metrics/summary` | Get metrics |
| GET | `/api/tickets/metrics/analytics` | Get analytics |

## Webhooks and health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/webhook/whatsapp` | Verify Meta webhook |
| POST | `/api/webhook/whatsapp` | Receive Meta events |
| GET | `/api/health` | Database readiness |
| GET | `/_app/health` | Application readiness |

## Pagination

Ticket listing supports:

```http
GET /api/tickets?search=&status=&page=1&pageSize=50
```

The default page size is 50.

The maximum page size is 100.

The response includes matching totals, per-status counts and pagination information.

---

# 16. Database Architecture

The application uses PostgreSQL with Prisma ORM.

The Prisma schema defines the relational data structure.

## Main database models

| Model | Description |
|---|---|
| User | Staff accounts |
| Team | Operational teams |
| TeamMember | Team membership |
| Customer | Customer identity |
| Ticket | Support requests |
| Message | Conversation messages |
| WebhookEvent | Incoming webhook events |
| TicketNote | Private notes |
| TicketAuditEvent | Audit trail |
| TicketStatusHistory | Status changes |
| AutomationRule | Automation configuration model |
| KnowledgeArticle | Knowledge article model |

The presence of automation and knowledge models does not mean that an automation execution engine or knowledge-search interface is implemented.

## Database migration strategy

Prisma migrations are stored under:

```text
backend/prisma/migrations/
```

The project uses additive v24 schema changes to preserve existing records and migration history.

Apply migrations with:

```bash
cd backend
npx prisma migrate deploy
```

Generate the Prisma client with:

```bash
npm run db:generate
```

Production migrations should only be applied after verifying the target database and creating an appropriate backup.

---

# 17. Demo Mode and Sample Data

The published demonstration environment is designed to let visitors explore the CRM without requiring Meta credentials.

The demo includes fictional customer records and simulated support interactions.

## Demo capabilities

- View sample customer tickets.
- Explore the Kanban board.
- Search sample records.
- Move tickets between statuses.
- Edit demonstration tickets.
- Create demonstration tickets.
- Reset sample records.

## Demo storage

The published Manus demo uses browser `localStorage`.

This means:

- Changes are saved in that browser.
- Visitors do not share demo changes.
- Demo changes are not stored in PostgreSQL.
- Demo records are not connected to WhatsApp.
- Demo records are not production customer records.

## Demo architecture

```mermaid
flowchart TD
    A[Visitor Opens Website]
    A --> B[Enter Demo Mode]
    B --> C[Load Fictional Records]
    C --> D[React Demo Dashboard]
    D --> E[Kanban Interactions]
    E --> F[Browser localStorage]
    F --> G[Refresh and Restore Demo]

    D --> H[Reset Demo]
    H --> C
```

The demo environment and production CRM backend are separate operating modes.

A demo interaction must never be presented as proof of a real WhatsApp API transaction.

---

# 18. Local Development and Installation

## Requirements

Install the following:

- Node.js compatible with the supplied lockfiles.
- npm.
- Docker Engine.
- Docker Compose.
- PostgreSQL 16 if running the database separately.

## Clone repository

```bash
git clone https://github.com/lucylow/Freelancer---WhatsApp-Ticket-Tracking-Board.git

cd Freelancer---WhatsApp-Ticket-Tracking-Board
```

## Configure environment

Copy the example environment file:

```bash
cp .env.example .env
```

Configure the required variables.

```env
NODE_ENV=development

PORT=5000

DATABASE_URL=postgresql://ticketboard:change-me@db:5432/ticketboard?schema=public

JWT_SECRET=replace-with-a-long-random-secret

ADMIN_EMAIL=admin@example.com

ADMIN_PASSWORD=replace-with-a-strong-password

META_APP_SECRET=your-meta-app-secret

WHATSAPP_VERIFY_TOKEN=your-verification-token

WHATSAPP_ACCESS_TOKEN=your-access-token

WHATSAPP_PHONE_NUMBER_ID=your-phone-number-id

WHATSAPP_BUSINESS_ACCOUNT_ID=your-business-account-id

GRAPH_API_VERSION=v23.0

CORS_ORIGIN=http://localhost:8080
```

Never use example credentials in production.

## Start with Docker Compose

```bash
docker compose up --build
```

The supplied Compose configuration exposes:

| Service | Port |
|---|---|
| Backend API | 5000 |
| Frontend | 8080 |
| PostgreSQL | Internal database service |

Open:

```text
http://localhost:8080
```

## Frontend development

```bash
npm ci --prefix frontend

npm run dev --prefix frontend
```

## Backend development

```bash
npm ci --prefix backend

npm run dev --prefix backend
```

## Production builds

Frontend:

```bash
npm run build --prefix frontend
```

Backend:

```bash
npm run build --prefix backend
```

---

# 19. Production Deployment and Operations

The production application is designed to run in a container environment.

The root Dockerfile builds the frontend and backend, generates Prisma Client, applies migrations and starts the application.

## Production architecture

```mermaid
flowchart TB
    Internet[Internet]
    HTTPS[HTTPS Domain]
    Container[Production Application Container]
    Frontend[React Static Build]
    API[Express API]
    PostgreSQL[(External PostgreSQL)]
    Meta[Meta WhatsApp Cloud API]

    Internet --> HTTPS
    HTTPS --> Container
    Container --> Frontend
    Container --> API
    API --> PostgreSQL
    Meta -->|Webhook| API
    API -->|Outbound Text| Meta
```

## PostgreSQL hosting requirement

The application schema is PostgreSQL-specific.

The initialized Manus managed database resource is MySQL and is not compatible with this Prisma schema.

For Manus production hosting, configure a separate external PostgreSQL service using the protected:

```env
CRM_DATABASE_URL
```

The application prefers this variable over `DATABASE_URL`.

Required production secrets include:

```text
CRM_DATABASE_URL
JWT_SECRET
ADMIN_EMAIL
ADMIN_PASSWORD
META_APP_SECRET
WHATSAPP_VERIFY_TOKEN
WHATSAPP_ACCESS_TOKEN
WHATSAPP_PHONE_NUMBER_ID
WHATSAPP_BUSINESS_ACCOUNT_ID
```

Only configure the Meta variables when connecting an authorized WhatsApp Business account.

## Health monitoring

Use:

```http
GET /api/health
```

The endpoint checks database connectivity.

A healthy response indicates that PostgreSQL is reachable.

An unavailable database produces an HTTP 503 response.

## Operational requirements

Production operators should configure:

- HTTPS.
- Protected runtime secrets.
- PostgreSQL backups.
- Database recovery procedures.
- Log monitoring.
- Webhook failure monitoring.
- Token rotation.
- Dependency updates.
- Deployment rollback procedures.

The public demonstration URL is not evidence that the separate PostgreSQL production configuration has been completed.

---

# 20. Testing, Limitations and Roadmap

## Testing

The project contains automated tests and build scripts.

Run backend tests:

```bash
npm test --prefix backend
```

Build the backend:

```bash
npm run build --prefix backend
```

Build the frontend:

```bash
npm run build --prefix frontend
```

Validate the Prisma schema:

```bash
cd backend

npx prisma validate
```

## Important acceptance tests

The production acceptance workflow should verify:

1. Administrator authentication.
2. Real incoming WhatsApp message delivery.
3. Webhook signature validation.
4. Automatic customer identification.
5. Ticket creation.
6. Original message preservation.
7. Customer phone and identity storage.
8. Ticket status changes.
9. Ticket search.
10. Database persistence after refresh.
11. Database persistence after application restart.
12. Duplicate webhook protection.

A genuine inbound WhatsApp message must be tested before claiming that the integration is operational.

## Current implementation boundaries

The following distinctions are important when operating or extending the project.

| Capability | Current status |
|---|---|
| React CRM frontend | Implemented |
| Three-stage ticket workflow | Implemented |
| Ticket editing and search | Implemented |
| Ticket priority | Implemented |
| PostgreSQL Prisma schema | Implemented |
| Meta webhook verification | Implemented in source |
| Durable webhook event inbox | Implemented in source |
| Staff and team APIs | Implemented in source |
| Ticket notes and audit history | Implemented in source |
| CSV export | Implemented in source |
| Backend analytics API | Implemented in source |
| Published browser-based demo | Available |
| Live PostgreSQL connection on published demo | Not configured or verified |
| Live WhatsApp account connection | Not configured or verified |
| Approved WhatsApp template sending | Not implemented |
| Secure cloud media storage | Not implemented |
| AI ticket classification | Not implemented |
| AI suggested replies | Not implemented |
| Configurable automation execution | Not implemented |
| Duplicate-customer resolution UI | Not implemented |
| Dedicated interactive staff and analytics screens | Not implemented |

The v24 source package also has outstanding dependency security advisories documented in its test report. These should be reviewed before handling real customer traffic.

## Future development roadmap

Potential future improvements include:

### Customer support enhancements

- Customer profile management screens.
- Advanced conversation search.
- Customer tagging.
- Duplicate customer resolution.
- Customer activity timeline.

### Team collaboration

- Dedicated staff management UI.
- Dedicated team management UI.
- Advanced workload assignment.
- Team performance dashboards.

### Automation

- Configurable ticket routing.
- SLA escalation.
- Follow-up reminders.
- Rule execution engine.
- Notification delivery.

### Messaging

- Approved WhatsApp template sending.
- Secure media download.
- Attachment storage.
- Media scanning.
- Rich message support.

### Intelligence

- AI ticket classification.
- AI conversation summaries.
- Suggested replies.
- Knowledge-base search.

### Analytics

- Interactive charts.
- Agent performance reporting.
- Response-time dashboards.
- Resolution trend analysis.

These items are development opportunities, not claims about existing functionality.

---

# Project Directory Structure

```text
WhatsApp-Support-CRM/
│
├── README.md
├── .env.example
├── .gitignore
├── Dockerfile
├── Dockerfile.demo
├── docker-compose.yml
│
├── backend/
│   ├── package.json
│   ├── tsconfig.json
│   │
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── seed-demo.ts
│   │   └── migrations/
│   │
│   └── src/
│       ├── auth.ts
│       ├── config.ts
│       ├── db.ts
│       ├── server.ts
│       ├── staff.ts
│       ├── tickets.ts
│       ├── whatsapp.ts
│       └── worker.ts
│
├── frontend/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.ts
│   │
│   └── src/
│       ├── App.tsx
│       ├── DemoApp.tsx
│       ├── main.tsx
│       ├── style.css
│       └── demo.css
│
├── docs/
│   ├── ACCEPTANCE.md
│   ├── API-V24.md
│   ├── ARCHITECTURE-V24.md
│   ├── DEMO.md
│   ├── DEPLOYMENT.md
│   ├── OPERATIONS.md
│   ├── TEST-REPORT-V24.md
│   ├── WORKER-RELIABILITY.md
│   └── screenshots/
│
└── public/
    └── whatscrm-mark.svg
```

---

# Contributing

Contributions are welcome.

When extending the application:

1. Preserve existing database migration history.
2. Avoid committing credentials or secrets.
3. Maintain TypeScript type safety.
4. Add tests for new backend functionality.
5. Validate webhook security.
6. Preserve idempotent message processing.
7. Keep demo data isolated from production.
8. Update the API and architecture documentation.
9. Verify frontend and backend builds.
10. Document any new external dependencies.

# Security

Never commit:

- Production access tokens.
- Meta application secrets.
- Database passwords.
- JWT signing keys.
- Administrator passwords.
- Real customer conversation exports.

Report security issues privately to the repository maintainer rather than publishing sensitive information.

# License

A license has not yet been specified for this repository.

All rights and reuse permissions should be determined by the repository owner before redistribution or commercial reuse.

---

<p align="center">
  <strong>WhatsApp Support CRM v24</strong><br/>
  Customer Communication · Ticket Management · Operational Visibility
</p>

<p align="center">
  <a href="https://whatscrm-nwuyqsz9.manus.space/">Explore the Demonstration</a>
</p>
