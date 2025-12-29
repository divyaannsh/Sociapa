# Ads Dashboard - Architecture Diagram

## Overview

This is a Next.js 14 application built using the App Router architecture. It's an admin dashboard for managing campaigns, clients, customers, leads, projects, proposals, invoices, and various business operations.

## Technology Stack

```
┌─────────────────────────────────────────────────────────┐
│                    Technology Stack                      │
├─────────────────────────────────────────────────────────┤
│ Frontend Framework:  Next.js 14 (App Router)           │
│ UI Library:          React 18.2                          │
│ Database:            MongoDB (MongoDB Atlas)            │
│ Charts:              ApexCharts, Recharts               │
│ Styling:             Bootstrap 5, SCSS                  │
│ File Processing:     XLSX                               │
│ Build Tool:          Next.js Built-in                    │
└─────────────────────────────────────────────────────────┘
```

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client Browser                               │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Next.js Application                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │  │
│  │  │   Pages      │  │  Components  │  │   Contexts   │       │  │
│  │  │  (App Router)│  │  (Reusable)  │  │  (State Mgmt) │       │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘       │  │
│  │         │                │                │                  │  │
│  │         └────────────────┴────────────────┘                  │  │
│  │                           │                                  │  │
│  │  ┌──────────────────────────────────────────────┐           │  │
│  │  │         API Routes (Next.js API Routes)      │           │  │
│  │  └──────────────────────────────────────────────┘           │  │
│  └───────────────────────────┬──────────────────────────────────┘  │
└───────────────────────────────┼────────────────────────────────────┘
                                │
                                │ HTTP Requests
                                │
┌───────────────────────────────▼────────────────────────────────────┐
│                    MongoDB Atlas (Cloud Database)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │  campaigns   │  │   clients    │  │   (others)   │            │
│  │  collection  │  │  collection  │  │ collections  │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
```

## Directory Structure

```
nextjs-admin/
│
├── app/                          # Next.js App Router Directory
│   ├── layout.js                # Root layout (Server Component)
│   ├── layout-client.js         # Client-side layout wrapper
│   ├── page.js                  # Home/Dashboard page
│   │
│   ├── api/                     # API Routes (Backend)
│   │   ├── campaigns/
│   │   │   ├── route.js         # GET campaigns
│   │   │   ├── create/
│   │   │   │   └── route.js     # POST create campaign
│   │   │   ├── update-rows/
│   │   │   │   └── route.js     # PUT update campaign rows
│   │   │   └── [id]/
│   │   │       └── route.js     # DELETE campaign by ID
│   │   └── clients/
│   │       ├── route.js         # GET/POST clients
│   │       └── [id]/
│   │           └── route.js     # PUT/DELETE client by ID
│   │
│   ├── campaigns/               # Campaign Management Pages
│   │   ├── all/
│   │   │   ├── page.js          # List all campaigns
│   │   │   └── ChartWrapper.js  # Chart component
│   │   └── create/
│   │       └── page.js          # Create new campaign
│   │
│   ├── clients/                 # Client Management Pages
│   │   ├── all/
│   │   │   └── page.js          # List all clients
│   │   └── create/
│   │       └── page.js          # Create new client
│   │
│   ├── customers/               # Customer Management
│   ├── leads/                   # Lead Management
│   ├── projects/                # Project Management
│   ├── proposal/                # Proposal Management
│   ├── invoice/                 # Invoice Management
│   ├── payment/                 # Payment Processing
│   ├── reports/                 # Reporting & Analytics
│   ├── analytics/               # Analytics Dashboard
│   ├── apps/                    # Integrated Apps
│   │   ├── calendar/
│   │   ├── chat/
│   │   ├── email/
│   │   ├── notes/
│   │   ├── storage/
│   │   └── tasks/
│   ├── settings/                # Application Settings
│   ├── widgets/                 # Widget Showcase
│   └── help/                    # Help & Documentation
│
├── components/                  # Reusable React Components
│   ├── Header.js                # Top navigation header
│   ├── Navigation.js            # Side navigation menu
│   ├── PageHeader.js            # Page title & breadcrumbs
│   ├── PageTemplate.js          # Reusable page template
│   ├── LoadingLink.js           # Link with loading state
│   └── PageTransitionLoader.js  # Page transition loader
│
├── contexts/                    # React Context Providers
│   └── PageTransitionContext.js # Page loading state context
│
├── hooks/                       # Custom React Hooks
│   └── useLoadingRouter.js      # Router with loading state
│
├── styles/                      # CSS Stylesheets
│   ├── index.css                # Main styles
│   ├── ClientsCreate.css        # Component-specific styles
│   └── responsive.css           # Responsive styles
│
├── public/                      # Static Assets
│   └── assets/
│       ├── css/                 # Compiled CSS files
│       ├── js/                  # JavaScript initialization files
│       ├── scss/                # SCSS source files
│       ├── images/              # Image assets
│       └── vendors/             # Third-party libraries
│
├── package.json                 # Dependencies & Scripts
├── next.config.js               # Next.js Configuration
├── setup-assets.js              # Asset setup script
└── README.md                    # Project Documentation
```

## Component Hierarchy

```
RootLayout (layout.js)
│
├── Navigation Component
│   └── Menu Items (Links to all routes)
│
├── Header Component
│   └── User menu, notifications, search
│
└── Main Content Area
    └── LayoutClient (layout-client.js)
        └── PageTransitionProvider
            └── PageTransitionLoader
                └── Current Page Component
                    ├── PageHeader (breadcrumbs)
                    └── Page Content
                        ├── Forms
                        ├── Tables
                        ├── Charts
                        └── Widgets
```

## Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Interaction                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Client Component (Page)                       │
│  - User triggers action (click, submit, etc.)                    │
│  - Component calls API route via fetch()                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Next.js API Route Handler                     │
│  - Receives HTTP request (GET, POST, PUT, DELETE)                │
│  - Validates request data                                       │
│  - Connects to MongoDB                                           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MongoDB Atlas Database                        │
│  - Executes query (find, insert, update, delete)                 │
│  - Returns data/result                                           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API Route Response                            │
│  - Formats response as JSON                                      │
│  - Returns to client component                                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Client Component Update                       │
│  - Receives response                                             │
│  - Updates component state                                       │
│  - Re-renders UI                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## API Routes Structure

```
API Routes (/api)
│
├── /api/campaigns
│   ├── GET    /api/campaigns?clientId={id}     # Get all campaigns (optionally filtered by client)
│   ├── POST   /api/campaigns/create            # Create new campaign
│   ├── PUT    /api/campaigns/update-rows       # Update campaign rows
│   └── DELETE /api/campaigns/[id]              # Delete campaign by ID
│
└── /api/clients
    ├── GET    /api/clients                     # Get all clients
    ├── POST   /api/clients                     # Create new client
    ├── PUT    /api/clients/[id]                # Update client by ID
    └── DELETE /api/clients/[id]                # Delete client by ID
```

## Routing Structure (App Router)

```
/ (root)
│
├── /                              # Dashboard (Home)
│
├── /campaigns
│   ├── /campaigns/all             # List all campaigns
│   └── /campaigns/create          # Create campaign
│
├── /clients
│   ├── /clients/all               # List all clients
│   └── /clients/create            # Create client
│
├── /customers
│   ├── /customers                 # List customers
│   ├── /customers/create          # Create customer
│   └── /customers/view/[id]       # View customer details
│
├── /leads
│   ├── /leads                     # List leads
│   ├── /leads/create              # Create lead
│   └── /leads/view/[id]           # View lead details
│
├── /projects
│   ├── /projects                  # List projects
│   ├── /projects/create           # Create project
│   └── /projects/view/[id]        # View project details
│
├── /proposal
│   ├── /proposal                  # List proposals
│   ├── /proposal/create           # Create proposal
│   ├── /proposal/edit/[id]        # Edit proposal
│   └── /proposal/view/[id]        # View proposal
│
├── /invoice
│   ├── /invoice/create            # Create invoice
│   └── /invoice/view/[id]         # View invoice
│
├── /payment                       # Payment processing
│
├── /reports
│   ├── /reports/leads             # Lead reports
│   ├── /reports/project           # Project reports
│   ├── /reports/sales             # Sales reports
│   └── /reports/timesheets        # Timesheet reports
│
├── /analytics                     # Analytics dashboard
│
├── /apps
│   ├── /apps/calendar             # Calendar app
│   ├── /apps/chat                 # Chat app
│   ├── /apps/email                # Email app
│   ├── /apps/notes                # Notes app
│   ├── /apps/storage              # Storage app
│   └── /apps/tasks                # Tasks app
│
├── /settings                      # Settings pages
│   ├── /settings/general
│   ├── /settings/email
│   ├── /settings/finance
│   └── ... (other settings)
│
├── /widgets                       # Widget showcase
│
└── /help                          # Help & documentation
```

## State Management

```
┌─────────────────────────────────────────────────────────────┐
│              State Management Architecture                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PageTransitionContext                                       │
│  ┌──────────────────────────────────────────────┐          │
│  │  - isLoading: boolean                         │          │
│  │  - setLoading: function                       │          │
│  └──────────────────────────────────────────────┘          │
│                    │                                         │
│                    ▼                                         │
│  useLoadingRouter Hook                                       │
│  ┌──────────────────────────────────────────────┐          │
│  │  - Wraps Next.js router                       │          │
│  │  - Adds loading state on navigation            │          │
│  └──────────────────────────────────────────────┘          │
│                                                              │
│  Component Local State (useState)                            │
│  ┌──────────────────────────────────────────────┐          │
│  │  - Form data                                  │          │
│  │  - UI state (modals, tabs, etc.)              │          │
│  │  - Fetched data (campaigns, clients, etc.)     │          │
│  └──────────────────────────────────────────────┘          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Database Schema

```
MongoDB Database: "dashboard"

Collections:
│
├── campaigns
│   ├── _id: ObjectId
│   ├── clientId: ObjectId (reference to clients)
│   ├── fileName: String
│   ├── uploadedAt: Date
│   └── rows: Array (campaign data rows)
│
└── clients
    ├── _id: ObjectId
    ├── companyName: String
    ├── username: String (unique, lowercase)
    ├── password: String
    └── createdAt: Date
```

## Asset Management

```
┌─────────────────────────────────────────────────────────────┐
│                    Asset Loading Strategy                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Static Assets (public/assets/)                              │
│  ├── CSS Files (Bootstrap, Theme)                            │
│  │   └── Loaded in <head> via <link> tags                   │
│  │                                                           │
│  ├── JavaScript Files                                        │
│  │   ├── Vendors (loaded via Next.js Script)                │
│  │   └── Page-specific init files (loaded dynamically)      │
│  │                                                           │
│  └── Images                                                  │
│      └── Referenced via /assets/images/...                  │
│                                                              │
│  Setup Process:                                              │
│  └── npm run setup → Copies assets to public/assets/        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Key Features & Modules

### 1. Campaign Management
- **List Campaigns**: View all campaigns with filtering by client
- **Create Campaign**: Upload and create new campaigns with data rows
- **Update Campaign**: Modify campaign rows
- **Delete Campaign**: Remove campaigns
- **Charts**: Visualize campaign data using ApexCharts

### 2. Client Management
- **List Clients**: View all registered clients
- **Create Client**: Register new clients with company details
- **Update Client**: Modify client information
- **Delete Client**: Remove clients

### 3. Business Operations
- **Customer Management**: CRUD operations for customers
- **Lead Management**: Track and manage leads
- **Project Management**: Manage projects and tasks
- **Proposal Management**: Create and manage proposals
- **Invoice Management**: Generate and manage invoices
- **Payment Processing**: Handle payments

### 4. Analytics & Reporting
- **Dashboard Analytics**: Overview of key metrics
- **Lead Reports**: Lead generation and conversion reports
- **Project Reports**: Project status and progress
- **Sales Reports**: Sales performance metrics
- **Timesheet Reports**: Time tracking reports

### 5. Integrated Apps
- **Calendar**: Schedule management
- **Chat**: Communication tool
- **Email**: Email management
- **Notes**: Note-taking app
- **Storage**: File storage
- **Tasks**: Task management

### 6. Settings & Configuration
- **General Settings**: Application-wide settings
- **Email Settings**: Email configuration
- **Finance Settings**: Financial configurations
- **Gateway Settings**: Payment gateway setup
- **Localization**: Language and region settings
- **SEO Settings**: Search engine optimization
- **Support Settings**: Support configuration

## Build & Deployment Flow

```
Development
│
├── npm install          # Install dependencies
├── npm run setup         # Copy assets to public/
└── npm run dev           # Start development server (localhost:3000)
│
Production
│
├── npm run build         # Build optimized production bundle
└── npm start             # Start production server
```

## Security Considerations

```
┌─────────────────────────────────────────────────────────────┐
│                    Security Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ⚠️  Current Implementation:                                 │
│  - MongoDB credentials hardcoded in API routes               │
│  - No authentication/authorization middleware               │
│  - No input validation/sanitization                          │
│  - No rate limiting                                          │
│                                                              │
│  🔒  Recommended Improvements:                                │
│  - Move MongoDB URI to environment variables                 │
│  - Implement authentication (JWT, NextAuth.js)              │
│  - Add input validation (Zod, Yup)                           │
│  - Implement rate limiting                                   │
│  - Add CORS configuration                                    │
│  - Sanitize user inputs                                      │
│  - Implement password hashing (bcrypt)                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Performance Optimizations

```
┌─────────────────────────────────────────────────────────────┐
│              Performance Optimization Strategy                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Next.js Built-in Optimizations:                             │
│  ├── Server-side rendering (SSR)                            │
│  ├── Static site generation (SSG)                           │
│  ├── Image optimization                                      │
│  └── Code splitting                                          │
│                                                              │
│  Script Loading Strategy:                                     │
│  ├── beforeInteractive: Critical vendor scripts             │
│  └── lazyOnload: Non-critical scripts                       │
│                                                              │
│  MongoDB Connection:                                          │
│  └── Connection per request (consider connection pooling)    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Dependencies

### Core Dependencies
- **next**: ^14.0.0 - Next.js framework
- **react**: ^18.2.0 - React library
- **react-dom**: ^18.2.0 - React DOM renderer
- **mongodb**: ^7.0.0 - MongoDB driver

### UI & Visualization
- **apexcharts**: ^4.0.0 - Chart library
- **react-apexcharts**: ^1.4.1 - React wrapper for ApexCharts
- **recharts**: ^3.4.1 - Alternative chart library

### Utilities
- **xlsx**: ^0.18.5 - Excel file processing

### Development Dependencies
- **eslint**: ^8.55.0 - Code linting
- **eslint-config-next**: ^14.0.0 - Next.js ESLint config

## Future Enhancements

```
┌─────────────────────────────────────────────────────────────┐
│                  Recommended Enhancements                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Authentication & Authorization                           │
│     - User login/logout                                      │
│     - Role-based access control                             │
│     - Session management                                     │
│                                                              │
│  2. API Improvements                                         │
│     - RESTful API design                                     │
│     - API versioning                                         │
│     - Request/response validation                            │
│     - Error handling middleware                              │
│                                                              │
│  3. Database Improvements                                    │
│     - Connection pooling                                     │
│     - Database abstraction layer                             │
│     - Migrations                                             │
│                                                              │
│  4. Testing                                                  │
│     - Unit tests                                             │
│     - Integration tests                                      │
│     - E2E tests                                              │
│                                                              │
│  5. Monitoring & Logging                                     │
│     - Error tracking (Sentry)                                │
│     - Analytics                                              │
│     - Performance monitoring                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Diagram Legend

```
┌─────┐     Box: Component/Module
│     │
└─────┘

───────     Line: Connection/Flow
   │         Arrow: Direction of flow
   ▼
```

---

**Last Updated**: Generated from codebase analysis
**Version**: 1.0.0
**Framework**: Next.js 14 (App Router)

