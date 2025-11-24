# UP Vendas Clone - Simplified Product & Reseller Management System

## Overview

**IMPORTANT: This platform has been adapted from the original UP Vendas multi-tenant system to work with a simplified Supabase database containing only 2 tables: `resellers` and `products`.**

This is a **simplified product and reseller listing system** that displays jewelry/product inventory and reseller information. The original UP Vendas multi-tenant features (companies, orders, commissions, payment links, withdrawals) have been **removed/disabled** to match the existing database schema.

### Current Features:
- **Dashboard**: View total count of resellers and products
- **Products Page**: Browse product catalog with description, barcode, category, price, and stock
- **Resellers Page**: View list of all resellers with name, email, phone, type, and level

### Disabled Features (no database tables available):
- Multi-tenant company management
- Order processing and sales tracking
- Payment link generation
- Commission calculations and financial management
- Withdrawal requests
- Analytics and reporting
- Store customization

## User Preferences

Preferred communication style: Simple, everyday language.

## Database Schema (Current)

The application works with these 2 tables only:

### Table: `resellers`
- id (uuid)
- nome (text) - Reseller full name
- cpf (text) - Brazilian CPF number
- telefone (text) - Phone number
- email (text) - Email address
- tipo (text) - Reseller type
- nivel (integer) - Reseller level
- created_at (timestamp)

### Table: `products`
- id (uuid)
- image (text) - Product image URL
- barcode (text) - Product barcode
- reference (text) - Product reference code
- description (text) - Product name/description
- number (text) - Product number
- color (text) - Product color
- category (text) - Product category (e.g., "COLAR", "Acessórios", "Eletrônicos")
- subcategory (text) - Product subcategory
- price (numeric) - Product price
- stock (integer) - Available stock quantity
- supplier (text) - Supplier name
- weight (numeric) - Product weight
- gold_plating_millesimal (numeric) - Gold plating details
- purchase_cost (numeric) - Purchase cost
- gold_plating_cost (numeric) - Gold plating cost
- rhodium_plating_cost (numeric) - Rhodium plating cost
- silver_plating_cost (numeric) - Silver plating cost
- varnish_cost (numeric) - Varnish cost
- labor_cost (numeric) - Labor cost
- wholesale_price (numeric) - Wholesale price
- nfe_data (jsonb) - NFe (Brazilian invoice) data
- created_at (timestamp)

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18 with TypeScript
- Vite as build tool and dev server
- React Router for navigation
- TanStack Query for server state management
- Shadcn/UI component library built on Radix UI primitives
- Tailwind CSS for styling with custom design tokens

**Key Design Patterns:**
- **Context-based State Management**: Two primary contexts (AuthContext, CompanyContext) manage global authentication and multi-tenant company data
- **Layout Components**: Shared layouts (AdminLayout, ResellerLayout) provide consistent navigation and branding across user types
- **Component Consolidation**: Related components grouped into single files (Cards.tsx) to minimize file count while maintaining organization
- **Dynamic Theming**: Runtime theme customization using CSS variables, allowing per-company branding with primary/secondary colors
- **Protected Routes**: Route-level authentication and role-based access control

**Architecture Decisions:**
- Chose context over Redux to reduce complexity for this scale
- Consolidated UI components to stay under 100 files while maintaining full functionality
- Implemented lazy loading preparation (structure supports code splitting)
- Mobile-first responsive design with Tailwind breakpoints

### Backend Architecture

**Primary Backend: Supabase (Lovable Cloud)**
- PostgreSQL database with Row Level Security (RLS) on all tables
- Supabase Auth for authentication with email/password
- Supabase Storage for file uploads (product images, company logos, store assets)
- Real-time subscriptions capability (not yet implemented but supported)

**Edge Functions (Deno Runtime):**
The platform uses serverless functions for business logic automation:

1. **calculate-commission**: Multi-level commission calculation with cascade or fixed-base methods
2. **release-balance**: Scheduled release of pending balances after holding period
3. **process-withdrawal**: Handles withdrawal requests with fee calculation
4. **create-payment-link**: Generates shareable payment links with product pre-selection
5. **process-payment**: Webhook handler for payment gateway callbacks
6. **create-checkout**: Checkout session creation
7. **send-notification**: Notification delivery system
8. **verify-payment**: Payment verification logic

**Database Schema Design:**
- 13 core tables with strategic indexes for performance
- ENUM types for type safety (plan_type, order_status, payment_status, etc.)
- Automatic timestamp triggers for created_at/updated_at
- JSON/JSONB columns for flexible data (commission_settings, gateway_credentials)
- Foreign key relationships enforcing referential integrity
- Unique token generation functions for payment links

**Multi-Tenancy Strategy:**
- Company-based isolation via company_id foreign keys
- RLS policies enforce data segregation at database level
- Each reseller belongs to one company, maintaining strict boundaries
- Subdomain/custom domain support for white-labeling

### Data Storage Solutions

**PostgreSQL (Supabase):**
Primary data store for all transactional and relational data including:
- Companies, resellers, customers
- Products, orders, order items
- Commissions, transactions, withdrawals
- Payment links, analytics events, notifications

**Supabase Storage:**
Three buckets for file management:
- `product-images`: Product photos and media
- `company-logos`: Company branding assets (logos, favicons)
- `reseller-stores`: Reseller storefront customization assets

**Storage Strategy:**
- Images uploaded via ImageUploader component with client-side compression
- Folder-based organization within buckets
- Public URLs for customer-facing assets
- Size limits enforced (5MB default, configurable per component)

### Authentication and Authorization

**Authentication:**
- Supabase Auth with email/password authentication
- JWT-based session management with automatic refresh
- Persistent sessions in localStorage
- Auth state synced across tabs

**Authorization Levels:**
1. **Platform Admin**: Full system access, manages all companies
2. **Company Admin**: Manages their company's products, resellers, settings
3. **Reseller**: Access to their store, sales, commissions, team
4. **Customer**: Public access to storefronts and order tracking

**Implementation:**
- AuthContext provides user session and role globally
- CompanyContext provides tenant context for company-specific data
- Route guards check user role before rendering protected pages
- Database RLS policies enforce authorization at data layer
- User roles stored in user_metadata (Supabase Auth) and synchronized to database

**Security Considerations:**
- RLS prevents cross-tenant data access
- API calls validate user ownership before mutations
- Sensitive credentials stored in encrypted gateway_credentials JSON
- HTTPS-only in production with Vite dev server configured for Replit

### Commission System Architecture

**Multi-Level Hierarchy:**
- Supports up to 10 levels deep (sponsor → downline relationships)
- Each reseller has optional sponsor_id pointing to upline
- Commission percentages configurable per level in company settings

**Calculation Methods:**
1. **Cascade**: Each level takes percentage of remaining amount after previous levels
2. **Fixed Base**: Each level takes percentage of original sale amount

**Financial Flow:**
- Sales create pending commissions for all upline levels
- Holding period (configurable, default 30 days) before balance release
- Automated release via scheduled edge function
- Withdrawal system with configurable fees (percentage + fixed)
- Balance tracking: available_balance vs pending_balance per reseller

**Design Rationale:**
Chosen cascade as default to incentivize recruiting while preventing commission overflow, but providing fixed-base option for companies preferring simpler structures.

## External Dependencies

### Payment Gateway Integration

**Stripe (Primary Gateway):**
- Stripe Connect for marketplace/split payment architecture
- Express accounts for resellers (simplified onboarding)
- Payment intents with automatic capture
- Webhook handling for payment status updates
- Credentials stored per-company in gateway_credentials JSON field

**Integration Structure:**
- Abstract gateway interface supports multiple providers
- Company-level gateway selection and credential storage
- Webhook endpoints for each gateway
- Mock implementation provided for development/testing

**Alternative Gateway Support:**
Design supports adding Mercado Pago, PagSeguro, or other Brazilian payment providers by implementing the same interface pattern.

### Third-Party Services

**Date Handling:**
- date-fns for date manipulation and formatting
- pt-BR locale for Brazilian Portuguese formatting
- Used for commission release scheduling, order tracking

**UI Component Library:**
- Radix UI primitives for accessible, unstyled components
- Shadcn/UI configuration for pre-styled components
- Lucide React for icons
- Embla Carousel for product galleries

**Development Tools:**
- ESLint with TypeScript support
- Vite for fast development and optimized builds
- Lovable Tagger plugin for component organization
- TypeScript with relaxed strictness for rapid prototyping

### APIs and Integrations

**Supabase Client SDK:**
- @supabase/supabase-js for database and auth operations
- Auto-generated TypeScript types from database schema
- Real-time subscription capability (infrastructure ready)

**React Query:**
- TanStack Query for server state management
- Automatic caching and background refetching
- Optimistic updates preparation
- Query key convention: `/api/{resource}` pattern

**Planned Integrations (Infrastructure Ready):**
- WhatsApp Business API for payment link sharing
- Email service (SendGrid/Postmark) for transactional emails
- SMS service for order notifications
- Google Analytics for storefront tracking

### Infrastructure Notes

**Hosting Platform:**
- Lovable/Replit environment with special configuration
- Vite dev server configured for Replit domains (.replit.dev, .repl.co)
- WebSocket HMR over wss:// protocol on port 443
- Environment variables for Supabase credentials

**Build Configuration:**
- Production builds via `npm run build`
- Development mode with `npm run dev`
- Preview builds for staging testing
- TypeScript compilation with path aliases (@/ → src/)

**Database Migrations:**
All schema changes managed through Supabase migrations in `supabase/migrations/` directory, ensuring version-controlled database evolution.