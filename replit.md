# VanishMe - Privacy-First Data Removal Platform

## Overview

VanishMe is a privacy-focused web application that automates GDPR and CCPA data removal requests to data brokers. The platform enables users to create target profiles (individuals whose data needs removal) and automatically generates, sends, and tracks legally-compliant data erasure requests across multiple jurisdictions (EU/GDPR, US/CCPA, UK).

**Core Purpose:** Streamline the process of exercising data privacy rights by automating the creation, sending, and tracking of data erasure requests across multiple data broker companies.

**Primary Users:** Privacy-conscious individuals or administrators managing data removal on behalf of others.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Full-Stack Architecture Pattern

**Chosen Approach:** Monolithic full-stack application with separate client/server directories sharing common TypeScript schemas

**Rationale:** 
- Simplifies deployment and development workflow
- Enables type-safe contracts between frontend and backend through shared schema definitions
- Reduces duplication and ensures consistency across the stack

**Alternatives Considered:**
- Separate repositories for frontend/backend: Rejected due to increased complexity for a single-team project
- Microservices: Overkill for the current scope and team size

### Frontend Architecture

**Framework Stack:**
- React 18+ with TypeScript for type safety
- Vite for fast builds and hot module replacement
- Wouter for lightweight client-side routing

**UI Component System:**
- Shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Design system inspired by Linear (clean dashboards), Notion (data density), and Stripe (trust/minimalism)

**State Management Strategy:**
- TanStack React Query for server state, caching, and data synchronization
- React Hook Form + Zod for form state and validation
- Custom hooks (useAuth) for authentication state

**Key Design Decisions:**
- Single-page application with conditional rendering based on authentication
- Component-driven architecture with clear separation of concerns (dashboard/, onboarding/, ui/)
- Optimistic UI updates with React Query mutations for better perceived performance

### Backend Architecture

**Runtime & Framework:**
- Node.js with Express.js for HTTP server
- TypeScript with ES modules for modern JavaScript features
- Session-based authentication (not JWT) for simplicity and security

**API Design:**
- RESTful endpoints following resource-oriented patterns
- Session cookies for authentication state (stored in PostgreSQL)
- Centralized error handling and request logging middleware

**Key Endpoints Structure:**
- `/api/auth/*` - Authentication and user session management
- `/api/targets/*` - Target profile CRUD operations
- `/api/requests/*` - Removal request management
- `/api/brokers/*` - Data broker information
- `/api/activities/*` - Activity logging and timeline

**Authentication Architecture:**
- Replit Auth integration via OpenID Connect (OIDC)
- Passport.js for authentication middleware
- PostgreSQL-backed session storage using connect-pg-simple
- 7-day session TTL with automatic token refresh

**Pros:**
- Session-based auth is simpler and more secure for server-rendered workflows
- Centralized session storage enables multi-device session management
- OIDC integration provides seamless Replit platform authentication

### Data Layer

**Database:** PostgreSQL via Neon serverless

**ORM:** Drizzle ORM for type-safe database queries and schema management

**Schema Design:**
- `users` - User accounts (integrated with Replit Auth)
- `targets` - Target profiles for data removal
- `brokers` - Data broker companies
- `removal_requests` - Individual removal requests with status tracking
- `activities` - Audit log of all system actions
- `sessions` - Authentication session storage (required by Replit Auth)

**Key Architectural Decisions:**
- One target profile per user (simplified MVP scope)
- Removal requests linked to both target and broker for many-to-many relationship
- Activity log captures all state changes for transparency and audit trails
- Timestamps on all entities for temporal tracking

**Rationale:**
- Drizzle provides better TypeScript integration than Prisma
- Neon serverless PostgreSQL reduces operational overhead
- Normalized schema prevents data duplication and maintains referential integrity

### Email Integration

**Service:** Nodemailer with SMTP configuration

**Template System:**
- Jurisdiction-specific email templates (GDPR, CCPA, UK)
- Dynamic template population with target profile data
- HTML and plain-text fallback support

**Key Design Decisions:**
- Email sending is optional (gracefully degrades if SMTP not configured)
- Templates stored in code for version control and easy modification
- Email sent status tracked in database for retry logic

**Rationale:**
- Nodemailer provides flexibility to use any SMTP provider
- Template-based approach ensures legal compliance consistency
- Graceful degradation allows development without SMTP credentials

### Design System

**Typography:**
- Primary: Inter font family for UI consistency
- Monospace: JetBrains Mono for technical data (emails, status codes)

**Color System:**
- HSL-based color tokens with CSS variables for theme flexibility
- Light mode default with dark mode infrastructure in place
- Semantic color naming (primary, destructive, muted, accent)

**Spacing & Layout:**
- Tailwind utility classes with custom spacing scale (2, 4, 6, 8, 12)
- Max-width containers (7xl for dashboards, 2xl for forms)
- Consistent border-radius values (9px lg, 6px md, 3px sm)

**Component Patterns:**
- Elevated cards with subtle shadows and borders
- Status badges with color-coded variants
- Responsive tables with hover states and actions

## External Dependencies

### Authentication & Identity
- **Replit Auth (OIDC)** - Primary authentication provider
- **Passport.js** - Authentication middleware and strategy management
- **OpenID Client** - OIDC protocol implementation

### Database & ORM
- **Neon Database** - Serverless PostgreSQL hosting
- **Drizzle ORM** - Type-safe database queries and migrations
- **connect-pg-simple** - PostgreSQL session store for Express

### Email Services
- **Nodemailer** - Email sending library (SMTP)
- **SMTP Provider** (environment-configured) - Actual email delivery service

### Frontend Libraries
- **React Query (@tanstack/react-query)** - Server state management
- **React Hook Form** - Form state management
- **Zod** - Runtime schema validation
- **Radix UI** - Unstyled accessible component primitives
- **Tailwind CSS** - Utility-first CSS framework
- **Wouter** - Lightweight routing
- **date-fns** - Date formatting and manipulation

### Build & Development Tools
- **Vite** - Frontend build tool and dev server
- **TypeScript** - Type system for JavaScript
- **ESBuild** - Fast JavaScript bundler for production backend
- **tsx** - TypeScript execution for development

### Platform Integration
- **Replit-specific plugins** - Vite plugins for Replit platform features (cartographer, dev-banner, runtime-error-modal)

**Configuration Notes:**
- All external services configured via environment variables
- Database URL and session secret are required for application startup
- SMTP credentials are optional (app degrades gracefully without email sending)
- Replit Auth configuration automatically provisioned in Replit environment