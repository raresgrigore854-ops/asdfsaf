# FileShare - File Upload & Download Platform

## Overview

FileShare is a client-side file management application that allows users to upload, store, and download files entirely within their browser. The application uses IndexedDB for persistent local storage, eliminating the need for server-side file storage. Built with React, TypeScript, and Express, it features a clean Material Design-inspired interface using shadcn/ui components and Tailwind CSS.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for lightweight client-side routing
- Single-page application (SPA) architecture

**State Management**
- TanStack Query (React Query) for asynchronous state management and data fetching
- Local component state using React hooks
- No global state management library (Redux, Zustand) - state is localized to components

**UI Component System**
- shadcn/ui component library (New York variant) for pre-built, accessible components
- Radix UI primitives as the foundation for complex interactive components
- Tailwind CSS for utility-first styling with custom design tokens
- Material Design principles adapted for a utility-focused approach

**Design System**
- Custom color system using CSS custom properties (HSL color space)
- Responsive layout system with mobile-first breakpoints
- Consistent spacing scale using Tailwind's spacing units
- Typography system with Inter/Roboto fonts for UI and monospace fonts for technical details

### Backend Architecture

**Server Framework**
- Express.js as the HTTP server
- ESM module system (type: "module" in package.json)
- TypeScript for type safety across the entire stack
- Minimal API surface - the application is primarily client-side

**File Storage Strategy**
- **Client-side storage using IndexedDB** - Files are stored entirely in the user's browser
- Custom `FileStorageDB` class wraps IndexedDB API with Promise-based methods
- Files stored as ArrayBuffer objects with metadata (name, size, type, uploadedAt)
- No server-side file persistence required

**Data Layer Design**
- Abstracted storage interface (`IStorage`) to allow swapping implementations
- In-memory storage implementation (`MemStorage`) for development/testing
- Storage operations return typed objects matching shared schema definitions

### Data Storage Solutions

**Client-Side Storage (Primary)**
- IndexedDB for persistent file storage in the browser
- Database name: "FileShareDB"
- Object store: "files" with auto-generated IDs
- Stores file metadata and binary data together

**Schema Definition**
- Zod schemas define data shapes and validation rules
- Shared between client and server via `shared/schema.ts`
- Type-safe data models generated from Zod schemas

**Database Configuration (Prepared but Not Used)**
- Drizzle ORM configured for PostgreSQL
- Neon Database serverless driver ready for future use
- Migration system set up but not actively used (files stored client-side only)

### External Dependencies

**UI Component Libraries**
- @radix-ui/* - Accessible, unstyled component primitives (accordion, dialog, dropdown, etc.)
- class-variance-authority - Type-safe variant generation for components
- cmdk - Command palette/search interface component
- embla-carousel-react - Carousel/slider functionality
- lucide-react - Icon library

**Data & Form Management**
- @tanstack/react-query - Server state management and caching
- react-hook-form - Form state management and validation
- @hookform/resolvers - Integration between react-hook-form and validation libraries
- zod - Runtime type validation and schema definition
- drizzle-zod - Zod schema generation from Drizzle ORM schemas

**Database & ORM (Configured)**
- drizzle-orm - TypeScript ORM for SQL databases
- @neondatabase/serverless - Serverless PostgreSQL driver
- drizzle-kit - Database migration management tool

**Styling & Utilities**
- tailwindcss - Utility-first CSS framework
- tailwind-merge - Merge Tailwind classes without conflicts
- clsx - Conditional class name construction
- date-fns - Date formatting and manipulation

**Routing & Navigation**
- wouter - Lightweight routing library (alternative to React Router)

**Development Tools**
- @replit/vite-plugin-* - Replit-specific development plugins for error handling and debugging
- tsx - TypeScript execution for development server
- esbuild - Fast JavaScript bundler for production builds

**Localization**
- date-fns/locale/ro - Romanian locale for date formatting (application appears to target Romanian users based on HTML lang attribute and UI text)