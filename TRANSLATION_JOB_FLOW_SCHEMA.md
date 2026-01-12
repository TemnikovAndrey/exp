# Translation Job Flow Schema - Complete API & Process Documentation

## Table of Contents
1. [API Endpoints Overview](#api-endpoints-overview)
2. [Complete Translation Job Flow](#complete-translation-job-flow)
3. [Decision Trees & Branches](#decision-trees--branches)
4. [Notification System](#notification-system)
5. [Payment Flow](#payment-flow)

---

## API Endpoints Overview

### Public Endpoints (No Authentication)
```
POST   /leads/quote/submit/              # Submit quote request
GET    /leads/quote/success/             # Quote submission success page
POST   /leads/contact/submit/            # Submit contact form
GET    /health/                          # Health check
GET    /healthz/                         # Alternative health check
```

### Authentication Endpoints
```
POST   /accounts/login/                  # User login
POST   /accounts/logout/                 # User logout
POST   /accounts/register/               # User registration
POST   /accounts/password/reset/         # Password reset request
POST   /accounts/password/reset/confirm/ # Password reset confirmation
```

### Client Endpoints (Authentication Required)
```
GET    /accounts/dashboard/              # Client dashboard
GET    /accounts/profile/edit/           # Edit client profile
GET    /projects/client/                 # List client projects
GET    /projects/client/<id>/            # Project detail
POST   /projects/client/<id>/accept-quote/ # Accept quote
POST   /projects/client/<id>/request-revision/ # Request revision
GET    /projects/client/<id>/files/      # Download project files
```

### Translator Endpoints (Authentication Required)
```
GET    /accounts/translator/dashboard/   # Translator dashboard
GET    /translators/jobs/                # List assigned jobs
GET    /translators/jobs/<id>/           # Job detail
POST   /translators/jobs/<id>/accept/    # Accept job assignment
POST   /translators/jobs/<id>/reject/    # Reject job assignment
POST   /translators/jobs/<id>/submit/    # Submit translation
POST   /translators/jobs/<id>/upload/    # Upload delivery files
GET    /translators/jobs/<id>/files/     # Download source files
```

### Staff/PM Endpoints (Authentication Required)
```
GET    /accounts/staff/dashboard/        # Staff dashboard
GET    /projects/staff/board/            # Project board (Kanban)
GET    /projects/staff/<id>/             # Project detail
POST   /projects/staff/create/           # Create project from quote
POST   /projects/staff/<id>/quote/       # Build/edit quote
POST   /projects/staff/<id>/bulk-assign/ # Bulk assign translators
POST   /projects/staff/job/<id>/assign/  # Assign translator to job
POST   /projects/staff/job/<id>/qa/      # QA review
POST   /projects/staff/job/<id>/approve/ # Approve translation
POST   /projects/staff/job/<id>/reject/  # Reject translation
```

### Billing Endpoints
```
GET    /billing/invoices/                # List invoices
GET    /billing/invoices/<id>/           # Invoice detail
POST   /billing/invoices/create/         # Create invoice
GET    /billing/invoices/<id>/pdf/       # Download invoice PDF
POST   /billing/invoices/<id>/pay/       # Initiate payment
GET    /billing/payment/success/         # Payment success page
GET    /billing/payment/cancel/          # Payment cancelled page
POST   /billing/webhook/stripe/          # Stripe webhook handler
```

### Communication Endpoints
```
GET    /communications/threads/          # List message threads
GET    /communications/threads/<id>/     # Thread detail
POST   /communications/threads/<id>/send/ # Send message
GET    /communications/notifications/    # List notifications
POST   /communications/notifications/<id>/read/ # Mark as read
```

### Live Chat Endpoints
```
POST   /chat/start/                      # Start chat session
POST   /chat/session/<id>/message/       # Send chat message
GET    /chat/session/<id>/messages/      # Get chat messages
GET    /chat/staff/sessions/             # Staff: list active sessions
GET    /chat/staff/session/<id>/         # Staff: chat interface
POST   /chat/staff/session/<id>/close/   # Staff: close session
```

### REST API Endpoints
```
GET    /api/projects/                    # List projects (paginated)
GET    /api/projects/<id>/               # Project detail
GET    /api/jobs/                        # List jobs
GET    /api/jobs/<id>/                   # Job detail
GET    /api/invoices/                    # List invoices
GET    /api/invoices/<id>/               # Invoice detail
POST   /api/auth/token/                  # Get API token
```

---

## Complete Translation Job Flow

### Stage 1: Quote Request (Public User)
```
┌─────────────────────────────────────────────────────────────────┐
│ 1. QUOTE REQUEST SUBMISSION                                     │
└─────────────────────────────────────────────────────────────────┘

User Action:
  └─> Fills multi-step quote form
      ├─> Step 1: Select source/target languages
      ├─> Step 2: Upload documents (up to 10 files)
      ├─> Step 3: Select urgency, certification, notarization
      └─> Step 4: Enter contact info (name, email, phone)

API Endpoint: POST /leads/quote/submit/

Backend Processing:
  1. Validate form data & CAPTCHA (Cloudflare Turnstile)
  2. Save files to quarantine (pending virus scan)
  3. Extract text from documents (OCR if needed)
     ├─> PDF: PyPDF2 or pdf2image + Tesseract
     ├─> DOCX: python-docx
     ├─> Images: Tesseract OCR
     └─> Fallback: AWS Textract
  4. Calculate word count and pages (250 words = 1 page)
  5. Calculate pricing using QuoteCalculator:
     ├─> Base: $30 (first 250 words) + $0.12/word (additional)
     ├─> Urgency multiplier (1.0x - 1.5x)
     ├─> Certification: $25/document
     └─> Notarization: $50/document
  6. Create QuoteRequest record
  7. Move files from quarantine to final storage
  8. Check if user exists by email
     ├─> If NO: Create new User account
     └─> If YES: Link to existing user
  9. Auto-login user (set session)

Notifications Triggered:
  ├─> Email to Staff: "New Quote Request #123"
  ├─> Email to Client: "Quote Request Received"
  └─> Telegram Bot: Notify staff of new lead

Database Changes:
  ├─> QuoteRequest created (status: pending)
  ├─> QuoteDocument created (×10 max)
  ├─> User created (if new)
  └─> Notification created

Response:
  └─> Redirect to /leads/quote/success/ with quote details
```

### Stage 2: Staff Review & Project Creation
```
┌─────────────────────────────────────────────────────────────────┐
│ 2. STAFF REVIEWS QUOTE REQUEST                                  │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Views quote request in Staff Dashboard
      └─> Clicks "Create Project"

API Endpoint: POST /projects/staff/create/

Backend Processing:
  1. Create Project from QuoteRequest
     ├─> Copy all metadata (languages, domain, word count)
     ├─> Set status: intake
     ├─> Assign PM (optional)
     └─> Link to QuoteRequest
  2. Create Quote for Project
     ├─> Copy pricing from QuoteRequest.total_price
     ├─> Set rush_multiplier based on urgency
     ├─> Add certification/notarization fees
     └─> Status: draft
  3. Copy all documents from QuoteRequest to ProjectFiles
     ├─> If Google Drive: Move to project folder structure
     └─> If S3: Copy to project bucket path
  4. Create Jobs (one per target language)
     ├─> Status: pending
     ├─> No translator assigned yet
     └─> Calculate due dates based on urgency

Database Changes:
  ├─> Project created (status: intake)
  ├─> Quote created (status: draft)
  ├─> ProjectFile created (×N documents)
  ├─> Job created (×N target languages)
  └─> QuoteRequest updated (status: converted)

Notifications Triggered:
  └─> None (internal staff action)

Response:
  └─> Redirect to /projects/staff/<id>/
```

### Stage 3: Quote Building & Sending
```
┌─────────────────────────────────────────────────────────────────┐
│ 3. STAFF BUILDS & SENDS QUOTE                                   │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Clicks "Build/Edit Quote"
      ├─> Reviews pricing
      ├─> Adjusts discount (if needed)
      ├─> Adds notes
      └─> Clicks "Send to Client"

API Endpoint: POST /projects/staff/<id>/quote/

Backend Processing:
  1. Update Quote details
     ├─> base_rate, rush_multiplier, discount
     ├─> certification_fee, notarization_fee
     └─> Recalculate total (if manually edited)
  2. Change Quote status: draft → sent
  3. Set sent_at timestamp
  4. Update Project status: intake → quoted

Database Changes:
  ├─> Quote updated (status: sent, sent_at: now)
  ├─> Project updated (status: quoted)
  └─> Notification created for client

Notifications Triggered:
  ├─> Email to Client: "Your Quote is Ready"
  │   ├─> Quote amount
  │   ├─> Breakdown (base, urgency, fees)
  │   ├─> Link to accept/reject
  │   └─> Payment link
  └─> Notification in Client Dashboard

Response:
  └─> Redirect to /projects/staff/<id>/
```

### Stage 4A: Client Accepts Quote (Happy Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 4A. CLIENT ACCEPTS QUOTE                                        │
└─────────────────────────────────────────────────────────────────┘

Client Action:
  └─> Views quote in Client Dashboard
      └─> Clicks "Accept Quote"

API Endpoint: POST /projects/client/<id>/accept-quote/

Backend Processing:
  1. Update Quote status: sent → accepted
  2. Set accepted_at timestamp
  3. Update Project status: quoted → in_progress
  4. Activate all Jobs (status: pending)

Database Changes:
  ├─> Quote updated (status: accepted, accepted_at: now)
  ├─> Project updated (status: in_progress)
  └─> Jobs updated (status: pending, ready for assignment)

Notifications Triggered:
  ├─> Email to Staff: "Quote Accepted - Project #123"
  ├─> Email to Client: "Quote Accepted - Next Steps"
  └─> Notification to PM

Response:
  └─> Redirect to /billing/invoices/create/?project=<id>
      (Staff creates invoice next)
```

### Stage 4B: Client Rejects Quote (Alternative Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 4B. CLIENT REJECTS QUOTE                                        │
└─────────────────────────────────────────────────────────────────┘

Client Action:
  └─> Clicks "Reject Quote"

API Endpoint: POST /projects/client/<id>/reject-quote/

Backend Processing:
  1. Update Quote status: sent → rejected
  2. Set rejected_at timestamp
  3. Update Project status: quoted → cancelled

Database Changes:
  ├─> Quote updated (status: rejected)
  └─> Project updated (status: cancelled)

Notifications Triggered:
  ├─> Email to Staff: "Quote Rejected - Project #123"
  └─> Email to Client: "Quote Rejection Confirmed"

Response:
  └─> Redirect to /accounts/dashboard/

END OF FLOW (Project cancelled)
```

### Stage 5: Invoice Creation & Payment
```
┌─────────────────────────────────────────────────────────────────┐
│ 5. INVOICE CREATION & PAYMENT                                   │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Creates invoice from accepted quote

API Endpoint: POST /billing/invoices/create/

Backend Processing:
  1. Create Invoice
     ├─> Link to Project and Client
     ├─> Copy total from Quote
     ├─> Generate invoice number (INV-YYYYMMDD-XXXX)
     ├─> Set due date (7 days default)
     └─> Status: open
  2. Generate PDF invoice (ReportLab)
  3. Update Project status: in_progress → invoiced

Database Changes:
  ├─> Invoice created (status: open)
  ├─> Project updated (status: invoiced)
  └─> Notification created for client

Notifications Triggered:
  ├─> Email to Client: "Invoice Ready - Payment Required"
  │   ├─> Invoice PDF attached
  │   ├─> Payment link
  │   └─> Due date
  └─> Notification in Client Dashboard

Client Action:
  └─> Clicks "Pay Now" in email or dashboard

API Endpoint: POST /billing/invoices/<id>/pay/

Backend Processing:
  1. Create Stripe Checkout Session
     ├─> Amount: invoice.total
     ├─> Currency: USD
     ├─> Success URL: /billing/payment/success/
     ├─> Cancel URL: /billing/invoices/<id>/
     └─> Metadata: invoice_id, project_id
  2. Redirect to Stripe Checkout

Response:
  └─> Redirect to Stripe Checkout (external)

Stripe Processing:
  └─> Customer enters card details
      ├─> SUCCESS → Webhook: checkout.session.completed
      └─> FAILURE → Webhook: payment_intent.payment_failed

Webhook Handler: POST /billing/webhook/stripe/

Backend Processing (on success):
  1. Verify webhook signature
  2. Extract payment details
  3. Create Payment record
     ├─> Link to Invoice
     ├─> Stripe Payment Intent ID
     ├─> Amount, currency, status
     └─> Payment method details
  4. Update Invoice status: open → paid
  5. Set paid_at timestamp
  6. Update Project status: invoiced → in_progress

Database Changes:
  ├─> Payment created (status: succeeded)
  ├─> Invoice updated (status: paid, paid_at: now)
  └─> Project updated (status: in_progress)

Notifications Triggered:
  ├─> Email to Client: "Payment Received - Thank You"
  ├─> Email to Staff: "Payment Received - Project #123"
  └─> Notification to PM

Response:
  └─> Redirect to /billing/payment/success/
```

