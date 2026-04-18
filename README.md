# RF-Hotel: Turismo Rural MVP

A property management system for rural tourism accommodations, built with a maximum reuse of open-source software to minimize development time and cost.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Setup Instructions](#setup-instructions)
- [Integration Points](#integration-points)
- [Project Status](#project-status)
- [Next Steps](#next-steps)

## Overview
RF-Hotel is a minimum viable product (MVP) for managing a rural tourism property with 3 rooms. The system enables:
- Direct online reservations
- Online payment processing
- Automatic fiscal document generation (via InvoiceXpress)
- Availability synchronization with OTAs (Airbnb, Booking.com) via iCal
- Basic contact management via a SaaS CRM

The MVP is designed to be built in 4-6 weeks with an estimated investment of €3,650-€6,400 (at €25/hour).

## Architecture
The system follows a "core ready" approach, leveraging existing open-source systems as the system-of-record and minimizing custom development through well-defined integration points.

```
flowchart LR
    U[Guest/Operator] -->|HTTPS| WEB[Website MVP]
    WEB --> CORE[Core OSS PMS+Booking (QloApps)]
    CORE --> DB[(Database - MySQL)]
    CORE --> PAY[Payment Gateway - Hosted Checkout]
    
    CORE --> OUTBOX[(Outbox Table)]
    OUTBOX --> W[Integration Worker]
    W --> IX[InvoiceXpress API]
    W --> MAIL[Transactional Email]
    DB --> BKP[Backups]
    CORE --> CHANNEL[(iCal Sync)]
    CHANNEL --> OTA[Airbnb/Booking.com]
    CORE --> CRM[SaaS CRM - Contact Sync]
```

### Components
1. **Core PMS+Booking**: QloApps (PHP-based) handling reservations, room management, availability calendars, and basic rates
2. **Website**: WordPress (for SEO/content flexibility) or QloApps built-in pages (to be decided)
3. **Integration Layer**: Custom worker service that:
   - Processes outbox events for fiscal document generation
   - Sends transactional emails
   - Handles webhook responses from payment gateways
4. **Database**: MySQL (inherited from QloApps/WordPress)
5. **External Services**:
   - Payment Gateway: Hosted checkout (e.g., Stripe) to minimize PCI scope
   - Fiscal Document API: InvoiceXpress (for invoices/receipts)
   - Channel Management: iCal synchronization with OTAs (availability only)
   - CRM: SaaS platform for contact synchronization (e.g., HubSpot free tier)

## Tech Stack
- **Backend/PMS**: QloApps (PHP, MySQL)
- **Website/CMS**: WordPress (PHP, MySQL) OR QloApps built-in pages
- **Integration Worker**: Python (or Node.js) - lightweight service for outbox processing
- **Database**: MySQL 5.7+ or 8.0
- **Web Server**: Apache/Nginx with PHP-FPM
- **Version Control**: Git (hosted on GitHub)
- **Deployment**: Standard LAMP stack with automated backups
- **APIs**: 
  - InvoiceXpress API (HTTPS, API key auth)
  - Payment Gateway API (hosted checkout reduces direct integration)
  - iCal (standard calendar format)
  - SaaS CRM API (varies by provider)

## Setup Instructions
### Prerequisites
- Git
- Docker & Docker Compose (for local development) OR
- LAMP server (Linux, Apache, MySQL, PHP) for production
- Accounts for external services:
  - InvoiceXpress (API key)
  - Payment Gateway (e.g., Stripe account)
  - SaaS CRM (e.g., HubSpot)
  - Domain hosting provider

### Local Development Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/RodmanPT/RF-Hotel.git
   cd RF-Hotel
   ```

2. Copy environment example and configure:
   ```bash
   cp .env.example .env
   # Edit .env with your local configuration
   ```

3. Start services with Docker Compose (recommended):
   ```bash
   docker-compose up -d
   ```
   Or manually install dependencies:
   - Install QloApps following [official documentation](https://qloapps.com/qloapps-installation-process/)
   - Install WordPress in subdirectory or subdomain
   - Set up MySQL databases for both systems
   - Configure virtual hosts to route traffic appropriately

4. Run database migrations (if applicable)
5. Start the integration worker service
6. Configure cron jobs for:
   - Outbox processing (every minute)
   - Backup verification
   - Log rotation

### Production Deployment
1. Provision a LAMP server (Ubuntu 20.04+ recommended)
2. Install required PHP extensions and Composer
3. Clone repository to `/var/www/rf-hotel`
4. Configure virtual hosts for:
   - Main website (port 80/443)
   - API endpoints (if separating concerns)
5. Set up SSL certificate (Let's Encrypt recommended)
6. Configure automated daily backups
7. Set up monitoring for service health
8. Establish deployment pipeline (GitHub Actions or similar)

## Integration Points
### 1. InvoiceXpress Integration (Fiscal Documents)
- **Trigger**: Reservation confirmation/payment
- **Pattern**: Outbox table + worker service
- **Documents**: Invoices, receipts, simplified invoices, credit notes
- **Features**: 
  - Automatic PDF generation (async with polling)
  - Retry logic for rate limits (429 responses)
  - Idempotency to prevent duplicate documents
- **API Endpoints**: POST `/invoices.json`, `/receipts.json`, etc.

### 2. Payment Processing
- **Method**: Hosted checkout via payment gateway (e.g., Stripe Checkout)
- **PCI Scope**: Minimized (SAQ A-EP)
- **Flow**:
  1. Guest selects payment option on confirmation page
  2. Redirect to gateway hosted checkout page
  3. Successful payment redirects back to site with session ID
  4. Site verifies payment via webhook or API lookup
  5. Reservation marked as paid
  6. Triggers fiscal document generation via outbox

### 3. Channel Management (OTA Synchronization)
- **Standard**: iCal (RFC 5545)
- **Frequency**: Every 15-30 minutes (configurable)
- **Data Synchronized**: 
  - Availability only (rates/restrictions not synced in MVP)
  - Last sync timestamp per room/channel
- **Process**:
  1. Worker exports availability to .ics file
  2. Uploads to OTA endpoints (Airbnb, Booking.com)
  3. Processes inbound iCal updates to block dates
  4. Handles sync errors and notifications

### 4. CRM Synchronization
- **Purpose**: Keep guest contact information consistent
- **Data Synced**: 
  - Name, email, phone, address
  - Reservation history (basic)
  - Opt-in status for communications
- **Frequency**: Real-time on reservation creation/update or batch hourly
- **Platform Examples**: HubSpot free tier, Zoho CRM, Pipedrive

### 5. Website & Booking Engine
- **Primary Actions**:
  - Browse available rooms and dates
  - View room details and amenities
  - Make reservation with guest information
  - Apply basic stay rules (min/max nights)
  - Proceed to payment
- **Secondary Features**:
  - Basic SEO (meta tags, sitemap)
  - Mobile-responsive design
  - Multi-language support (PT/EN initially)
  - Cancellation policy display

## Project Status
- **Core System Selected**: QloApps (reuse level 3)
- **Website Approach**: To be decided (WordPress separate vs QloApps built-in)
- **Payment Gateway**: To be selected by board
- **CRM Platform**: To be selected by board
- **Completed Tasks**:
  - Environment setup and base hosting configuration (REM-89)
  - QloApps core configuration (REM-90)
  - WordPress website setup (REM-91)
- **Pending Tasks** (awaiting board decisions):
  - Payment gateway integration
  - iCal channel management
  - CRM SaaS integration
  - InvoiceXpress integration
  - Test strategy and UAT planning
  - Security hardening and monitoring

## Next Steps
1. **Board Decisions Required**:
   - Select payment gateway (recommend hosted checkout like Stripe)
   - Confirm QloApps as core PMS+Booking system
   - Choose website approach (WordPress or QloApps built-in)
   - Select SaaS CRM platform for contact synchronization

2. **After Board Decisions**:
   - CTO will create remaining subtasks for:
     - Payment gateway integration
     - iCal channel management
     - CRM integration
     - InvoiceXpress integration
     - Test planning
     - Security setup

3. **Target Timeline**:
   - **Start Date**: May 4, 2026 (pending board decisions)
   - **Duration**: 4-6 weeks
   - **Go-live Target**: Early June 2026

## Contributing
This project follows the MVP económico variant defined by the board. 
Please consult the technical brief in `docs/technical_brief_summary.md` for full context.

## License
[To be determined based on selected OSS components]
## Acknowledgments
- QloApps team for the excellent open-source PMS+Booking system
- WordPress community for the flexible CMS platform
- InvoiceXpress for fiscal document API serving Portugal
- All open-source projects that enable this MVP approach

---
*README maintained by CTO office*
*Last updated: $(date)"