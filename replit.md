# AyurTrace - Blockchain Herbal Traceability Platform

## Overview

AyurTrace is a comprehensive blockchain-based traceability system for Ayurvedic herbs, specifically designed to track the end-to-end journey of herbs like Ashwagandha from farm to consumer. The platform enables transparent supply chain management by recording every step of an herb's journey through geo-tagged collection events, processing steps, quality tests, and consumer verification via QR codes.

The system addresses the fragmented nature of Ayurvedic herbal supply chains in India by creating an immutable, decentralized ledger that ensures consistent quality, authenticity, and sustainability compliance throughout the supply chain.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Library**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming support
- **State Management**: TanStack Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation for type-safe form schemas

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Schema Validation**: Zod schemas shared between client and server
- **API Pattern**: RESTful APIs with JSON responses
- **File Structure**: Monorepo structure with shared types and schemas

### Database Design
- **Database**: PostgreSQL with Neon serverless hosting
- **Tables**: 
  - Users (roles: farmer, processor, lab, admin)
  - Collection Events (GPS-tagged harvest records)
  - Processing Steps (drying, grinding, storage phases)
  - Quality Tests (lab results and certifications)
  - QR Codes (consumer-facing product identifiers)
  - Blockchain Transactions (immutable audit trail)
  - Consumer Scans (tracking consumer engagement)

### Key Features
- **GPS Tracking**: Real-time geo-tagging of collection events with latitude/longitude coordinates
- **Supply Chain Stages**: Complete tracking through collection, processing, quality testing, and packaging
- **QR Code Generation**: Dynamic QR codes linking to consumer portal for product verification
- **Dashboard Analytics**: Real-time metrics and monitoring of supply chain operations
- **Blockchain Integration**: Immutable transaction records for audit trail and verification
- **Consumer Portal**: Public-facing interface for product authenticity verification

### Data Flow Architecture
- Collection events capture GPS coordinates and initial herb data
- Processing steps record transformation phases with environmental conditions
- Quality tests store lab results and compliance certificates
- QR codes are generated linking batches to consumer-accessible information
- Blockchain transactions create an immutable audit trail for all operations

## External Dependencies

### Core Infrastructure
- **@neondatabase/serverless**: PostgreSQL database hosting and connection pooling
- **drizzle-orm**: Type-safe database operations and migrations
- **drizzle-kit**: Database schema management and migration tools

### Frontend Dependencies
- **@tanstack/react-query**: Server state management and caching
- **@radix-ui/***: Accessible UI component primitives (dialogs, forms, navigation)
- **@hookform/resolvers**: Form validation integration
- **wouter**: Lightweight routing library
- **zod**: Runtime type validation and schema definition

### Development Tools
- **vite**: Fast build tool and development server
- **typescript**: Type safety across the entire application
- **tailwindcss**: Utility-first CSS framework
- **eslint/prettier**: Code quality and formatting

### Blockchain Integration
- The application is designed to integrate with permissioned blockchain networks (Hyperledger Fabric or Corda) for immutable record keeping
- Smart contracts would enforce geo-fencing rules, seasonal restrictions, and quality validations
- Currently implements a database-based transaction log as a foundation for blockchain integration

### Third-Party Services
- **GPS/Location Services**: Browser geolocation API for collection event tracking
- **QR Code Libraries**: For generating and parsing QR codes linking products to traceability data
- **Laboratory APIs**: Integration endpoints for automated quality test result imports
- **SMS Gateways**: For offline data synchronization in rural areas (planned feature)