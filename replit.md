# Speed Test Hub

## Overview

Speed Test Hub is a web application that provides multiple interactive performance testing tools to measure and improve cognitive and motor skills. The platform offers five distinct test types: typing speed, reaction time, mouse accuracy, memory recall, and number sequence processing. Users can track their performance with real-time metrics and view personal bests for each test category.

The application features a clean, Material Design-inspired interface with gaming aesthetics that provides immediate feedback and data visualization while maintaining a distraction-free testing environment.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript, using Vite as the build tool and development server.

**Routing**: Client-side routing implemented with Wouter, a lightweight routing library. The application is primarily a single-page application with a home page containing all test interfaces.

**State Management**: Component-level state using React hooks (`useState`, `useEffect`, `useRef`) for managing test states, timers, and user interactions. No global state management library is used.

**Data Fetching**: TanStack Query (React Query) for server state management, handling API calls, caching, and automatic refetching. Queries are configured to not refetch on window focus and have infinite stale time for optimal performance.

**UI Component System**: Shadcn/ui components built on Radix UI primitives, providing accessible and customizable UI elements. The design follows the "new-york" style variant with a neutral color scheme.

**Styling**: Tailwind CSS with custom design tokens defined in CSS variables. The application uses a consistent spacing system (4, 6, 8, 12, 16) and follows Material Design principles with gaming-inspired performance aesthetics.

**Typography**: 
- Primary font: Inter (via Google Fonts) for general UI
- Monospace font: JetBrains Mono for displaying metrics (WPM, reaction times, scores)
- Font hierarchy uses consistent sizing from text-sm to text-6xl

**Component Structure**: The application uses a tab-based interface with five main test components:
1. **TypingTest**: Displays text for users to type, tracks WPM and accuracy in real-time
2. **ReactionTest**: Visual stimulus-response testing with millisecond precision
3. **MouseTest**: Target clicking game measuring accuracy over time
4. **MemoryTest**: Simon-style sequence memorization game
5. **SequenceTest**: Number sequence memorization and recall

Each test component manages its own state machine with states like "idle", "active", "complete" and handles timer management, user input, and score calculation independently.

### Backend Architecture

**Server Framework**: Express.js with TypeScript, running in ESM mode.

**API Design**: RESTful API with three main endpoints:
- `POST /api/test-results` - Save test results
- `GET /api/test-results/best/:testType` - Get personal best for specific test
- `GET /api/test-results/best` - Get all personal bests

**Data Validation**: Zod schemas generated from Drizzle ORM definitions ensure type-safe validation of incoming data.

**Storage Layer**: Abstracted through an `IStorage` interface with an in-memory implementation (`MemStorage`). This allows for easy swapping to persistent storage solutions. The storage layer implements business logic for determining "best" scores based on test type (highest WPM for typing, lowest ms for reaction, etc.).

**Development Features**: 
- Request/response logging middleware for API routes
- Vite middleware integration for hot module replacement in development
- Custom error handling with process exit on Vite errors

### Data Storage Solutions

**ORM**: Drizzle ORM configured for PostgreSQL with schema definitions in `shared/schema.ts`.

**Schema Design**: Single `test_results` table with columns:
- `id` (UUID, primary key)
- `testType` (text) - discriminator for test type
- `score` (real) - main metric value
- `accuracy` (real, optional) - for typing and mouse tests
- `duration` (integer, optional) - test duration in seconds
- `metadata` (text, optional) - JSON string for additional data

**Current Implementation**: Uses in-memory storage (Map-based) for development. The schema is defined and migration-ready for PostgreSQL deployment via Drizzle Kit.

**Migration Strategy**: Drizzle Kit configured to generate migrations in `./migrations` directory with PostgreSQL dialect. Database credentials read from `DATABASE_URL` environment variable.

### Authentication and Authorization

**Current State**: No authentication system implemented. The application operates as a single-user or session-based system without persistent user accounts.

**Future Consideration**: The storage interface and API design support adding user identification later (could add `userId` to test results schema).

### External Dependencies

**Third-Party UI Libraries**:
- Radix UI primitives (@radix-ui/*) - Accessible component primitives for dialogs, dropdowns, tabs, etc.
- Lucide React - Icon library for consistent iconography
- Class Variance Authority - Utility for creating variant-based component APIs
- CMDK - Command menu component
- Embla Carousel - Carousel/slider functionality
- Vaul - Drawer component primitive

**Data & Forms**:
- React Hook Form (@hookform/resolvers) - Form state management
- Zod - Schema validation and type inference
- Drizzle Zod - Bridge between Drizzle schemas and Zod validation

**Database & ORM**:
- Drizzle ORM - Type-safe database toolkit
- @neondatabase/serverless - PostgreSQL client for serverless environments

**State Management**:
- TanStack Query - Server state management and caching

**Build Tools**:
- Vite - Build tool and dev server
- TypeScript - Type safety across the stack
- Tailwind CSS - Utility-first CSS framework
- PostCSS with Autoprefixer - CSS processing

**Development Tools**:
- TSX - TypeScript execution for Node.js
- ESBuild - JavaScript bundler for production builds
- Replit-specific plugins - Runtime error modal, cartographer, dev banner

**Runtime**:
- Express - Web server framework
- Wouter - Client-side routing
- Date-fns - Date manipulation utilities

**Fonts**: Google Fonts for Inter, Architects Daughter, DM Sans, Fira Code, and Geist Mono (loaded via HTML).

**Path Aliases**: Configured in TypeScript and Vite:
- `@/*` maps to `client/src/*`
- `@shared/*` maps to `shared/*`
- `@assets/*` maps to `attached_assets/*`