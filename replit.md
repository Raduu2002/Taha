# Fast Food Restaurant Employee App

## Overview

This is a restaurant order management system designed specifically for fast food restaurant employees. The application provides a touch-optimized interface for managing order workflows, allowing staff to track orders through different stages: New, In Preparation, Ready, and Delivered. The system prioritizes functionality and efficiency over visual flair, with large touch targets and clear visual hierarchy optimized for busy restaurant environments.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, built using Vite
- **UI Library**: Shadcn/ui components with Radix UI primitives
- **Styling**: Tailwind CSS with custom design system optimized for dark mode restaurant environments
- **State Management**: TanStack Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Theme**: Dark mode optimized with status-based color system using HSL values

### Backend Architecture
- **Runtime**: Node.js with Express server
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Authentication**: Replit-based OIDC authentication with session management
- **API Design**: RESTful endpoints with proper error handling and request logging
- **Session Storage**: PostgreSQL-backed session store using connect-pg-simple

### Database Design
- **Primary Database**: PostgreSQL via Neon serverless
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Key Tables**:
  - `users`: User management for Replit authentication
  - `orders`: Core order data with status tracking
  - `sessions`: Session storage for authentication

### Authentication System
- **Provider**: Replit OIDC integration
- **Session Management**: Server-side sessions with PostgreSQL storage
- **Security**: HTTP-only cookies with secure flags and CSRF protection
- **User Flow**: Automatic redirect to Replit login, session persistence across requests

### Order Management System
- **Status Workflow**: Four-stage order lifecycle (Nuevo → En preparación → Listo → Entregado)
- **Real-time Updates**: Query-based state management with manual refresh capability
- **Search & Filter**: Client-side filtering by status and search by customer details
- **Touch Optimization**: Large buttons and cards designed for mobile/tablet use in restaurant environment

### Development Environment
- **Build System**: Vite with hot module replacement
- **Type Safety**: Full TypeScript coverage across client, server, and shared schemas
- **Development Tools**: Runtime error overlay, source maps, and development banner
- **Code Quality**: ESLint configuration and TypeScript strict mode

### UI/UX Design Principles
- **Material Design**: Adapted for touch-optimized productivity in restaurant settings
- **Color System**: Status-based colors with high contrast for quick recognition
- **Typography**: Inter font family with clear hierarchy and readable sizes
- **Responsive Design**: Mobile-first approach with touch targets minimum 44px
- **Accessibility**: High contrast ratios and keyboard navigation support

## External Dependencies

### Core Framework Dependencies
- **React**: UI library with hooks and functional components
- **Express**: Node.js web framework for API server
- **TypeScript**: Type safety across the entire application

### Database & ORM
- **@neondatabase/serverless**: Serverless PostgreSQL connection pooling
- **drizzle-orm**: Type-safe ORM with PostgreSQL support
- **drizzle-zod**: Zod integration for runtime schema validation

### Authentication
- **openid-client**: OIDC authentication with Replit integration
- **passport**: Authentication middleware framework
- **express-session**: Session management middleware
- **connect-pg-simple**: PostgreSQL session store

### UI Components & Styling
- **@radix-ui/***: Unstyled accessible UI primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library with consistent design

### State Management & API
- **@tanstack/react-query**: Server state management and caching
- **wouter**: Lightweight client-side routing
- **zod**: Runtime type validation and schema definition

### Development Tools
- **vite**: Fast build tool and development server
- **@replit/vite-plugin-***: Replit-specific development enhancements
- **esbuild**: Fast JavaScript bundler for production builds