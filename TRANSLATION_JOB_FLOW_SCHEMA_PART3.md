# Translation Job Flow Schema - Part 3: Decision Trees & Complete Flow Diagram

## Complete Decision Tree

```
START: Guest Visits Website
│
├─> Fills Quote Form
│   └─> POST /leads/quote/submit/
│       ├─> SUCCESS
│       │   ├─> Account Created (if new user)
│       │   ├─> Auto-Login
│       │   ├─> Email: "Quote Request Received"
│       │   ├─> Email to Staff: "New Quote Request"
│       │   ├─> Telegram: Staff notification
│       │   └─> Redirect to Success Page
│       │
│       └─> FAILURE (validation error)
│           └─> Show error message
│
├─> Staff Reviews Quote Request
│   └─> POST /projects/staff/create/
│       ├─> Project Created
│       ├─> Quote Created (draft)
│       ├─> Jobs Created (pending)
│       └─> Files Copied
│
├─> Staff Sends Quote
│   └─> POST /projects/staff/<id>/quote/
│       ├─> Quote Status: draft → sent
│       ├─> Project Status: intake → quoted
│       ├─> Email to Client: "Quote Ready"
│       └─> Notification Created
│
├─> CLIENT DECISION POINT #1: Accept or Reject Quote?
│   │
│   ├─> ACCEPT QUOTE
│   │   └─> POST /projects/client/<id>/accept-quote/
│   │       ├─> Quote Status: sent → accepted
│   │       ├─> Project Status: quoted → in_progress
│   │       ├─> Email to Staff: "Quote Accepted"
│   │       ├─> Email to Client: "Quote Accepted"
│   │       └─> Continue to Invoice Creation
│   │
│   └─> REJECT QUOTE
│       └─> POST /projects/client/<id>/reject-quote/
│           ├─> Quote Status: sent → rejected
│           ├─> Project Status: quoted → cancelled
│           ├─> Email to Staff: "Quote Rejected"
│           └─> END FLOW (Project Cancelled)
│
├─> Staff Creates Invoice
│   └─> POST /billing/invoices/create/
│       ├─> Invoice Created (status: open)
│       ├─> PDF Generated
│       ├─> Email to Client: "Invoice Ready"
│       └─> Project Status: in_progress → invoiced
│
├─> CLIENT DECISION POINT #2: Pay Invoice?
│   │
│   ├─> PAY NOW
│   │   └─> POST /billing/invoices/<id>/pay/
│   │       ├─> Redirect to Stripe Checkout
│   │       ├─> Customer Enters Card
│   │       │   │
│   │       │   ├─> PAYMENT SUCCESS
│   │       │   │   └─> Webhook: checkout.session.completed
│   │       │   │       ├─> Payment Created
│   │       │   │       ├─> Invoice Status: open → paid
│   │       │   │       ├─> Project Status: invoiced → in_progress
│   │       │   │       ├─> Email to Client: "Payment Received"
│   │       │   │       ├─> Email to Staff: "Payment Received"
│   │       │   │       └─> Continue to Translator Assignment
│   │       │   │
│   │       │   └─> PAYMENT FAILED
│   │       │       └─> Webhook: payment_intent.payment_failed
│   │       │           ├─> Email to Client: "Payment Failed"
│   │       │           └─> Redirect to Invoice Page (retry)
│   │
│   └─> DELAY PAYMENT
│       └─> Invoice remains open
│           └─> Reminder emails sent (daily)
│
├─> Staff Assigns Translator
│   └─> POST /projects/staff/job/<id>/assign/
│       ├─> Job Updated (assigned_translator, due_at)
│       ├─> Email to Translator: "New Job Assignment"
│       └─> Notification Created
│
├─> TRANSLATOR DECISION POINT #1: Accept or Reject Job?
│   │
│   ├─> ACCEPT JOB
│   │   └─> POST /translators/jobs/<id>/accept/
│   │       ├─> Job Status: pending → accepted
│   │       ├─> Email to PM: "Translator Accepted"
│   │       ├─> Email to Translator: "Acceptance Confirmed"
│   │       └─> Continue to Translation Work
│   │
│   └─> REJECT JOB
│       └─> POST /translators/jobs/<id>/reject/
│           ├─> Job Status: pending (unassigned)
│           ├─> assigned_translator: null
│           ├─> Email to PM: "Translator Rejected"
│           └─> LOOP BACK to Translator Assignment
│
├─> Translator Downloads Source Files
│   └─> GET /translators/jobs/<id>/files/
│       └─> Files Downloaded
│
├─> Translator Starts Work
│   └─> POST /translators/jobs/<id>/start/
│       └─> Job Status: accepted → in_progress
│
├─> Translator Submits Translation
│   └─> POST /translators/jobs/<id>/submit/
│       ├─> Files Uploaded (up to 30)
│       ├─> JobDeliveryFile Created
│       ├─> Job Status: in_progress → submitted
│       ├─> Email to PM: "Translation Submitted"
│       └─> Email to Translator: "Submission Confirmed"
│
├─> QA DECISION POINT: Approve or Request Revisions?
│   │
│   ├─> APPROVE TRANSLATION
│   │   └─> POST /projects/staff/job/<id>/approve/
│   │       ├─> QARecord Created (decision: approved)
│   │       ├─> Job Status: qa → approved
│   │       ├─> Email to Translator: "Translation Approved"
│   │       ├─> Check if ALL jobs approved?
│   │       │   │
│   │       │   ├─> YES (All Jobs Approved)
│   │       │   │   ├─> Project Status: in_progress → delivered
│   │       │   │   ├─> Email to Client: "Project Complete"
│   │       │   │   └─> Continue to Client Review
│   │       │   │
│   │       │   └─> NO (Some Jobs Pending)
│   │       │       └─> Wait for other jobs
│   │
│   └─> REQUEST REVISIONS
│       └─> POST /projects/staff/job/<id>/reject/
│           ├─> QARecord Created (decision: revisions_needed)
│           ├─> Job Status: qa → in_progress
│           ├─> RevisionRequest Created
│           ├─> Email to Translator: "Revisions Requested"
│           └─> LOOP BACK to Translation Submission
│
├─> Client Downloads Translated Files
│   └─> GET /projects/client/<id>/files/
│       └─> Files Downloaded
│
└─> CLIENT DECISION POINT #3: Accept or Request Revision?
    │
    ├─> ACCEPT DELIVERY
    │   └─> POST /projects/client/<id>/accept-delivery/
    │       ├─> Project Status: delivered → completed
    │       ├─> Email to Client: "Thank You"
    │       ├─> Email to PM: "Project Completed"
    │       ├─> Email to Translator: "Project Completed"
    │       └─> END FLOW (SUCCESS!)
    │
    └─> REQUEST REVISION
        └─> POST /projects/client/<id>/request-revision/
            ├─> RevisionRequest Created
            ├─> Project Status: delivered → revision_requested
            ├─> Jobs Status: approved → in_progress
            ├─> Email to PM: "Revision Requested"
            ├─> Email to Translator: "Revision Requested"
            └─> LOOP BACK to Translation Submission
```

---

## Notification System Matrix

### Email Notifications

| Event | Recipient | Template | Trigger |
|-------|-----------|----------|---------|
| Quote Request Submitted | Client | `quote_request_received.html` | POST /leads/quote/submit/ |
| Quote Request Submitted | Staff | `new_quote_request_staff.html` | POST /leads/quote/submit/ |
| Quote Ready | Client | `quote_ready.html` | POST /projects/staff/<id>/quote/ |
| Quote Accepted | Client | `quote_accepted_client.html` | POST /projects/client/<id>/accept-quote/ |
| Quote Accepted | Staff | `quote_accepted_staff.html` | POST /projects/client/<id>/accept-quote/ |
| Quote Rejected | Client | `quote_rejected_client.html` | POST /projects/client/<id>/reject-quote/ |
| Quote Rejected | Staff | `quote_rejected_staff.html` | POST /projects/client/<id>/reject-quote/ |
| Invoice Ready | Client | `invoice_ready.html` | POST /billing/invoices/create/ |
| Payment Received | Client | `payment_received_client.html` | Webhook: checkout.session.completed |
| Payment Received | Staff | `payment_received_staff.html` | Webhook: checkout.session.completed |
| Payment Failed | Client | `payment_failed.html` | Webhook: payment_intent.payment_failed |
| Job Assigned | Translator | `job_assigned.html` | POST /projects/staff/job/<id>/assign/ |
| Job Accepted | PM | `job_accepted_pm.html` | POST /translators/jobs/<id>/accept/ |
| Job Accepted | Translator | `job_accepted_translator.html` | POST /translators/jobs/<id>/accept/ |
| Job Rejected | PM | `job_rejected_pm.html` | POST /translators/jobs/<id>/reject/ |
| Translation Submitted | PM | `translation_submitted_pm.html` | POST /translators/jobs/<id>/submit/ |
| Translation Submitted | Translator | `translation_submitted_translator.html` | POST /translators/jobs/<id>/submit/ |
| Translation Approved | Translator | `translation_approved.html` | POST /projects/staff/job/<id>/approve/ |
| Revisions Requested | Translator | `revisions_requested.html` | POST /projects/staff/job/<id>/reject/ |
| Project Complete | Client | `project_complete.html` | Auto (all jobs approved) |
| Project Complete | PM | `project_complete_pm.html` | Auto (all jobs approved) |
| Project Completed | Translator | `project_completed_translator.html` | POST /projects/client/<id>/accept-delivery/ |
| Revision Requested | PM | `client_revision_requested_pm.html` | POST /projects/client/<id>/request-revision/ |
| Revision Requested | Translator | `client_revision_requested_translator.html` | POST /projects/client/<id>/request-revision/ |

### Telegram Bot Notifications

| Event | Recipient | Message | Trigger |
|-------|-----------|---------|---------|
| New Quote Request | Staff (all) | "🔔 New Quote Request #123" | POST /leads/quote/submit/ |
| New Live Chat | Assigned Staff | "💬 New Chat Session" | POST /chat/start/ |
| Urgent Job Deadline | Translator | "⏰ Job Due in 2 Hours" | Celery Beat (scheduled) |
| Payment Received | PM | "💰 Payment Received - $500" | Webhook: checkout.session.completed |

### In-App Notifications

| Event | Recipient | Type | Link |
|-------|-----------|------|------|
| Quote Ready | Client | `quote_ready` | `/projects/client/<id>/` |
| Invoice Ready | Client | `invoice_ready` | `/billing/invoices/<id>/` |
| Payment Received | Client | `payment_received` | `/billing/invoices/<id>/` |
| Job Assigned | Translator | `job_assigned` | `/translators/jobs/<id>/` |
| Translation Approved | Translator | `translation_approved` | `/translators/jobs/<id>/` |
| Revisions Requested | Translator | `revisions_requested` | `/translators/jobs/<id>/` |
| Project Complete | Client | `project_complete` | `/projects/client/<id>/` |
| New Message | All | `new_message` | `/communications/threads/<id>/` |

---

## Status Flow Diagrams

### Project Status Flow
```
intake → quoted → in_progress → invoiced → in_progress → delivered → completed
   ↓        ↓                                                  ↓
cancelled  cancelled                                  revision_requested
                                                              ↓
                                                        in_progress
                                                              ↓
                                                          delivered
```

### Quote Status Flow
```
draft → sent → accepted → (used for project)
         ↓
      rejected
```

### Job Status Flow
```
pending → accepted → in_progress → submitted → qa → approved
   ↑         ↓            ↑           ↓        ↓
   └─────rejected         └───────────┘    revisions_needed
                                                ↓
                                           in_progress
```

### Invoice Status Flow
```
draft → open → paid
         ↓      ↑
      failed ───┘
         ↓
      voided
```

### Payment Status Flow
```
pending → processing → succeeded
            ↓
          failed
```

---

## API Response Codes

### Success Responses
- `200 OK` - Successful GET request
- `201 Created` - Resource created successfully
- `204 No Content` - Successful DELETE request
- `302 Found` - Redirect after POST

### Client Error Responses
- `400 Bad Request` - Invalid data submitted
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Permission denied
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation error

### Server Error Responses
- `500 Internal Server Error` - Server error
- `503 Service Unavailable` - Service temporarily down

---

## Webhook Events

### Stripe Webhooks (POST /billing/webhook/stripe/)

| Event Type | Action | Database Changes |
|------------|--------|------------------|
| `checkout.session.completed` | Payment successful | Payment created, Invoice paid, Project status updated |
| `payment_intent.succeeded` | Payment confirmed | Payment status updated |
| `payment_intent.payment_failed` | Payment failed | Payment failed, Email sent |
| `charge.refunded` | Refund processed | Payment refunded, Invoice status updated |

---

## Background Tasks (Celery)

### Scheduled Tasks (Celery Beat)

| Task | Schedule | Action |
|------|----------|--------|
| `cleanup_old_notifications` | Daily 3 AM | Delete notifications older than 30 days |
| `send_job_reminders` | Daily 9 AM | Email translators about upcoming deadlines |
| `send_invoice_reminders` | Daily 10 AM | Email clients about unpaid invoices |
| `recompute_monthly_kpis` | 1st of month 1 AM | Calculate monthly KPIs |
| `cleanup_quarantine_files` | Daily 2 AM | Delete quarantine files older than 24 hours |

### Async Tasks

| Task | Trigger | Action |
|------|---------|--------|
| `send_email_notification` | Various events | Send email via SendGrid |
| `process_quote_document` | File upload | Extract text, count words |
| `scan_file_for_viruses` | File upload | ClamAV scan (if enabled) |
| `generate_invoice_pdf` | Invoice creation | Generate PDF with ReportLab |
| `send_telegram_notification` | Various events | Send message via Telegram Bot |

---

## Error Handling & Retry Logic

### File Upload Errors
```python
try:
    # Upload file
    file.save()
except FileUploadError:
    # Move to quarantine
    # Log error
    # Notify admin
    # Show user-friendly message
```

### Payment Errors
```python
try:
    # Process payment
    stripe.PaymentIntent.create()
except stripe.error.CardError:
    # Card declined
    # Email client
    # Show retry option
except stripe.error.StripeError:
    # Stripe API error
    # Log to Sentry
    # Retry after 5 minutes
```

### Email Sending Errors
```python
try:
    # Send email
    sg.send(message)
except SendGridException:
    # Queue for retry (Celery)
    # Max 3 retries
    # Log failure
```

---

## Security Checkpoints

### Authentication Required
- All `/accounts/dashboard/` endpoints
- All `/projects/` endpoints (except public quote form)
- All `/billing/` endpoints (except webhook)
- All `/translators/` endpoints
- All `/communications/` endpoints

### Permission Checks
- Client can only view their own projects
- Translator can only view assigned jobs
- Staff can view all projects
- PM can view managed projects
- Owner can view everything

### File Access Control
- Signed URLs for S3/Google Drive (expire after 1 hour)
- Verify user owns project before file download
- Log all file access attempts
- Rate limit downloads (10 per minute)

---

## Complete Flow Summary

**Total Stages:** 9 main stages  
**Decision Points:** 5 critical decision points  
**Alternative Paths:** 7 alternative/error paths  
**API Endpoints:** 50+ endpoints  
**Email Notifications:** 20+ templates  
**Telegram Notifications:** 4 types  
**Database Tables:** 15+ tables involved  
**Background Tasks:** 10+ Celery tasks  

**Average Happy Path Duration:**
- Quote to Project: 1-2 hours (staff review)
- Payment Processing: 5-10 minutes
- Translator Assignment: 1-24 hours
- Translation Work: 1-7 days (depending on urgency)
- QA Review: 2-4 hours
- Client Review: 1-2 days
- **Total: 2-10 days** (depending on urgency and complexity)

