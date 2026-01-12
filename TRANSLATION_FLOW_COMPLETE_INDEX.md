# Complete Translation Job Flow - Master Index

## 📋 Overview

This documentation provides a **complete, detailed schema** of the entire translation job workflow in the LinguaPlatform system, from initial quote request through final delivery and client acceptance.

---

## 📚 Documentation Structure

### Part 1: Foundation & Initial Stages
**File:** `TRANSLATION_JOB_FLOW_SCHEMA.md`

**Contents:**
- **API Endpoints Overview** - All 50+ endpoints categorized by role
- **Stage 1:** Quote Request Submission (Public)
- **Stage 2:** Staff Review & Project Creation
- **Stage 3:** Quote Building & Sending
- **Stage 4A:** Client Accepts Quote (Happy Path)
- **Stage 4B:** Client Rejects Quote (Alternative Path)
- **Stage 5:** Invoice Creation & Payment Processing

**Key Topics:**
- Public quote form workflow
- File upload and OCR processing
- Pricing calculation (new word-based formula)
- User account auto-creation
- Stripe payment integration
- Webhook handling

---

### Part 2: Job Execution & Delivery
**File:** `TRANSLATION_JOB_FLOW_SCHEMA_PART2.md`

**Contents:**
- **Stage 6A:** Staff Assigns Translator
- **Stage 6B:** Translator Accepts Job (Happy Path)
- **Stage 6C:** Translator Rejects Job (Alternative Path)
- **Stage 7A:** Translator Downloads Source Files
- **Stage 7B:** Translator Starts Work
- **Stage 7C:** Translator Submits Translation
- **Stage 8A:** QA Review
- **Stage 8B:** QA Approval (Happy Path)
- **Stage 8C:** QA Rejection - Revisions Needed (Alternative Path)
- **Stage 9A:** All Jobs Approved - Project Complete
- **Stage 9B:** Client Downloads Files
- **Stage 9C:** Client Accepts Delivery (Happy Path)
- **Stage 9D:** Client Requests Revision (Alternative Path)

**Key Topics:**
- Translator assignment workflow
- Job acceptance/rejection logic
- File delivery system (up to 30 files)
- QA review process
- Revision request handling
- Project completion

---

### Part 3: Decision Trees & System Details
**File:** `TRANSLATION_JOB_FLOW_SCHEMA_PART3.md`

**Contents:**
- **Complete Decision Tree** - Visual representation of all paths
- **Notification System Matrix** - Email, Telegram, In-App
- **Status Flow Diagrams** - Project, Quote, Job, Invoice, Payment
- **API Response Codes** - Success, Client Error, Server Error
- **Webhook Events** - Stripe integration details
- **Background Tasks** - Celery scheduled and async tasks
- **Error Handling & Retry Logic**
- **Security Checkpoints**
- **Complete Flow Summary**

**Key Topics:**
- All decision points mapped
- 20+ email notification templates
- Telegram bot integration
- Status transitions
- Background processing
- Security and permissions

---

## 🎯 Quick Navigation

### For New Developers
**Start Here:**
1. Read Part 1 - Understand the initial flow (quote to payment)
2. Read Part 2 - Understand job execution and delivery
3. Read Part 3 - Study decision trees and system details

### For API Developers
**Start Here:**
1. Part 1 → API Endpoints Overview
2. Part 3 → API Response Codes
3. Part 3 → Webhook Events

### For Project Managers
**Start Here:**
1. Part 1 → Complete workflow from quote to payment
2. Part 2 → Job assignment and QA process
3. Part 3 → Complete Decision Tree

### For QA Engineers
**Start Here:**
1. Part 2 → Stage 8 (QA Review)
2. Part 3 → Decision Trees
3. Part 3 → Error Handling

---

## 📊 Flow Statistics

### System Scale
- **Total Stages:** 9 main stages
- **Decision Points:** 5 critical decision points
- **Alternative Paths:** 7 alternative/error paths
- **API Endpoints:** 50+ endpoints
- **Email Templates:** 20+ notification templates
- **Telegram Notifications:** 4 types
- **Database Tables:** 15+ tables involved
- **Background Tasks:** 10+ Celery tasks
- **Status Transitions:** 25+ state changes


## 🔄 Main Flow Paths

### Happy Path (Success)
```
Quote Request → Project Created → Quote Sent → Quote Accepted 
→ Invoice Created → Payment Received → Translator Assigned 
→ Job Accepted → Translation Submitted → QA Approved 
→ Project Delivered → Client Accepts → COMPLETED ✅
```

### Alternative Path 1: Quote Rejected
```
Quote Request → Project Created → Quote Sent → Quote Rejected 
→ Project Cancelled ❌
```

### Alternative Path 2: Translator Rejects Job
```
... → Translator Assigned → Job Rejected → Reassign Translator 
→ Continue Flow
```

### Alternative Path 3: QA Requests Revisions
```
... → Translation Submitted → QA Review → Revisions Requested 
→ Translator Resubmits → QA Approved → Continue Flow
```

### Alternative Path 4: Client Requests Revision
```
... → Project Delivered → Client Reviews → Revision Requested 
→ Translator Resubmits → QA Approved → Project Delivered 
→ Client Accepts → COMPLETED ✅
```

---

## 🔔 Notification Triggers

### Email Notifications (20+ Templates)
- Quote request received (Client & Staff)
- Quote ready (Client)
- Quote accepted/rejected (Client & Staff)
- Invoice ready (Client)
- Payment received/failed (Client & Staff)
- Job assigned (Translator)
- Job accepted/rejected (PM & Translator)
- Translation submitted (PM & Translator)
- Translation approved (Translator)
- Revisions requested (Translator)
- Project complete (Client, PM, Translator)
- Client revision requested (PM & Translator)

### Telegram Bot Notifications
- New quote request (All Staff)
- New live chat session (Assigned Staff)
- Urgent job deadline (Translator)
- Payment received (PM)

### In-App Notifications
- All major status changes
- New messages in threads
- Deadline reminders
- Payment confirmations

---

## 🔐 Security & Permissions

### Authentication Levels
1. **Public** - Quote form, contact form
2. **Client** - View own projects, pay invoices, download files
3. **Translator** - View assigned jobs, submit translations
4. **Staff/PM** - Manage projects, assign jobs, QA review
5. **Owner** - Full system access

### File Access Control
- Signed URLs (S3/Google Drive) - 1 hour expiry
- User ownership verification
- Download logging
- Rate limiting (10/minute)

### Payment Security
- Stripe PCI compliance
- Webhook signature verification
- Secure token handling
- SSL/TLS encryption

---

## 🛠️ Technical Integration Points

### External Services
1. **Stripe** - Payment processing
2. **SendGrid** - Email delivery
3. **Telegram Bot API** - Staff notifications
4. **Google Drive API** - File storage (optional)
5. **AWS S3** - File storage (optional)
6. **AWS Textract** - OCR processing (fallback)
7. **Cloudflare Turnstile** - CAPTCHA protection

### Background Processing
1. **Celery Workers** - Async task processing
2. **Celery Beat** - Scheduled tasks
3. **Redis** - Message broker & cache

### Database Operations
- **PostgreSQL** - Primary database
- **Transactions** - Critical operations
- **Indexes** - Performance optimization
- **Constraints** - Data integrity

---

## 📈 Monitoring & Analytics

### Health Checks
- `/health/` - Application health
- `/healthz/` - Alternative health check
- Container health checks (Docker)

### Logging
- Request/Response logging
- Error tracking (Sentry)
- File access logging
- Payment transaction logging

### KPIs Tracked
- Quote conversion rate
- Average project duration
- Translator acceptance rate
- QA approval rate
- Client satisfaction
- Revenue metrics

---

## 🔄 State Machines

### Project States
```
intake → quoted → in_progress → invoiced → delivered → completed
  ↓        ↓                                    ↓
cancelled cancelled                      revision_requested
```

### Job States
```
pending → accepted → in_progress → submitted → qa → approved
   ↑         ↓            ↑           ↓        ↓
   └─────rejected         └───────────┘   revisions_needed
```

### Invoice States
```
draft → open → paid
         ↓      ↑
      failed ───┘
         ↓
      voided
```

## 📞 Support & Resources

### Documentation Files
- `TRANSLATION_JOB_FLOW_SCHEMA.md` - Part 1
- `TRANSLATION_JOB_FLOW_SCHEMA_PART2.md` - Part 2
- `TRANSLATION_JOB_FLOW_SCHEMA_PART3.md` - Part 3
- `TRANSLATION_FLOW_COMPLETE_INDEX.md` - This file

### Related Documentation
- `TECHNICAL_DOCUMENTATION.md` - System architecture
- `ARCHITECTURE.md` - Infrastructure details
- `PAYMENT_SYSTEM_SETUP.md` - Stripe integration
- `START_HERE.md` - Deployment guide

### Code References
- `leads/views.py` - Quote request handling
- `projects/views.py` - Project management
- `billing/views.py` - Payment processing
- `accounts/views.py` - Dashboards
- `leads/quote_calculator.py` - Pricing logic

---

## 🎯 Key Takeaways

1. **9 Main Stages** - From quote request to completion
2. **5 Decision Points** - Critical user/system choices
3. **7 Alternative Paths** - Error handling and edge cases
4. **50+ API Endpoints** - Complete REST API coverage
5. **20+ Email Templates** - Comprehensive notification system
6. **Multi-Role System** - Client, Translator, Staff, PM, Owner
7. **Secure Payment Flow** - Stripe integration with webhooks
8. **File Management** - Upload, storage, delivery (Google Drive/S3)
9. **QA Process** - Quality assurance with revision workflow
10. **Background Tasks** - Celery for async processing

---

**Last Updated:** January 12, 2026  
**Documentation Version:** 1.0  
**Covers:** Complete translation workflow from quote to delivery  
**Audience:** Developers, Project Managers, QA Engineers, API Integrators