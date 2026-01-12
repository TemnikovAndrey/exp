# Translation Job Flow Schema - Part 2: Job Execution & Delivery

## Stage 6: Translator Assignment

### Stage 6A: Staff Assigns Translator
```
┌─────────────────────────────────────────────────────────────────┐
│ 6A. STAFF ASSIGNS TRANSLATOR TO JOB                             │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Views project detail
      └─> Clicks "Assign Translators" or "Bulk Assign"

API Endpoint: POST /projects/staff/<id>/bulk-assign/
         OR: POST /projects/staff/job/<id>/assign/

Backend Processing:
  1. Validate translator availability
  2. Check language pair compatibility
  3. Assign translator to Job(s)
  4. Set due_at based on urgency
  5. Update Job status: pending → pending (awaiting acceptance)

Database Changes:
  ├─> Job updated (assigned_translator, due_at)
  └─> Notification created for translator

Notifications Triggered:
  ├─> Email to Translator: "New Job Assignment"
  │   ├─> Project details
  │   ├─> Source/target languages
  │   ├─> Word count
  │   ├─> Due date
  │   ├─> Link to accept/reject
  │   └─> Download source files link
  └─> Notification in Translator Dashboard

Response:
  └─> Redirect to /projects/staff/<id>/
```

### Stage 6B: Translator Accepts Job (Happy Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 6B. TRANSLATOR ACCEPTS JOB                                      │
└─────────────────────────────────────────────────────────────────┘

Translator Action:
  └─> Views job in Translator Dashboard
      └─> Clicks "Accept Job"

API Endpoint: POST /translators/jobs/<id>/accept/

Backend Processing:
  1. Update Job status: pending → accepted
  2. Set accepted_at timestamp
  3. Create Thread for project communication

Database Changes:
  ├─> Job updated (status: accepted, accepted_at: now)
  ├─> Thread created (if not exists)
  └─> Notification created for PM

Notifications Triggered:
  ├─> Email to PM: "Translator Accepted Job - Project #123"
  ├─> Email to Translator: "Job Acceptance Confirmed"
  └─> Notification to PM

Response:
  └─> Redirect to /translators/jobs/<id>/
```

### Stage 6C: Translator Rejects Job (Alternative Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 6C. TRANSLATOR REJECTS JOB                                      │
└─────────────────────────────────────────────────────────────────┘

Translator Action:
  └─> Clicks "Reject Job"
      └─> Enters rejection reason (optional)

API Endpoint: POST /translators/jobs/<id>/reject/

Backend Processing:
  1. Update Job status: pending → pending (unassigned)
  2. Clear assigned_translator
  3. Set rejection_reason
  4. Log rejection in internal notes

Database Changes:
  ├─> Job updated (assigned_translator: null, status: pending)
  └─> Notification created for PM

Notifications Triggered:
  ├─> Email to PM: "Translator Rejected Job - Project #123"
  │   └─> Rejection reason
  └─> Notification to PM

Response:
  └─> Redirect to /accounts/translator/dashboard/

LOOP BACK TO STAGE 6A (Staff assigns different translator)
```

---

## Stage 7: Translation Work

### Stage 7A: Translator Downloads Source Files
```
┌─────────────────────────────────────────────────────────────────┐
│ 7A. TRANSLATOR DOWNLOADS SOURCE FILES                           │
└─────────────────────────────────────────────────────────────────┘

Translator Action:
  └─> Views job detail
      └─> Clicks "Download Source Files"

API Endpoint: GET /translators/jobs/<id>/files/

Backend Processing:
  1. Verify translator is assigned to job
  2. Get all ProjectFiles (kind: source)
  3. Generate signed URLs (if S3/Google Drive)
  4. Create ZIP archive (if multiple files)
  5. Log download activity

Response:
  └─> File download or ZIP archive
```

### Stage 7B: Translator Starts Work
```
┌─────────────────────────────────────────────────────────────────┐
│ 7B. TRANSLATOR STARTS TRANSLATION                               │
└─────────────────────────────────────────────────────────────────┘

Translator Action:
  └─> Clicks "Start Translation"

API Endpoint: POST /translators/jobs/<id>/start/

Backend Processing:
  1. Update Job status: accepted → in_progress
  2. Set started_at timestamp

Database Changes:
  └─> Job updated (status: in_progress, started_at: now)

Notifications Triggered:
  └─> Notification to PM (optional)

Response:
  └─> Redirect to /translators/jobs/<id>/
```

### Stage 7C: Translator Submits Translation
```
┌─────────────────────────────────────────────────────────────────┐
│ 7C. TRANSLATOR SUBMITS COMPLETED TRANSLATION                    │
└─────────────────────────────────────────────────────────────────┘

Translator Action:
  └─> Uploads translated files (up to 30 files)
      └─> Clicks "Submit for QA"

API Endpoint: POST /translators/jobs/<id>/submit/

Backend Processing:
  1. Validate uploaded files
     ├─> File type validation
     ├─> Size limits (50MB per file)
     ├─> MIME type checking
     └─> Save to quarantine
  2. Move files from quarantine to delivery folder
  3. Create JobDeliveryFile records
  4. Update Job status: in_progress → submitted
  5. Set submitted_at timestamp

File Storage Path:
  quote_documents/YYYY/MM/DD/Quote_{ID}/TRANSLATED/{filename}

Database Changes:
  ├─> Job updated (status: submitted, submitted_at: now)
  ├─> JobDeliveryFile created (×N files)
  └─> Notification created for PM/QA reviewer

Notifications Triggered:
  ├─> Email to PM: "Translation Submitted - Job #456"
  │   ├─> Job details
  │   ├─> Translator name
  │   ├─> Submission time
  │   └─> Link to QA review
  ├─> Email to Translator: "Submission Confirmed"
  └─> Notification to PM

Response:
  └─> Redirect to /translators/jobs/<id>/
```

---

## Stage 8: Quality Assurance (QA)

### Stage 8A: QA Review
```
┌─────────────────────────────────────────────────────────────────┐
│ 8A. STAFF PERFORMS QA REVIEW                                    │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Views job in "Jobs Needing QA" section
      └─> Clicks "QA Review"
      └─> Downloads translated files
      └─> Reviews quality

API Endpoint: GET /projects/staff/job/<id>/qa/

Backend Processing:
  1. Update Job status: submitted → qa
  2. Display QA review form

Database Changes:
  └─> Job updated (status: qa)
```

### Stage 8B: QA Approval (Happy Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 8B. QA REVIEWER APPROVES TRANSLATION                            │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Fills QA review form
      ├─> Score (0-5)
      ├─> Issues found (optional)
      ├─> Comments
      └─> Decision: APPROVE

API Endpoint: POST /projects/staff/job/<id>/approve/

Backend Processing:
  1. Create QARecord
     ├─> Reviewer, score, issues, comments
     └─> Decision: approved
  2. Update Job status: qa → approved
  3. Set approved_at timestamp
  4. Check if ALL jobs in project are approved
     ├─> If YES: Update Project status → delivered
     └─> If NO: Keep Project status as in_progress

Database Changes:
  ├─> QARecord created (decision: approved)
  ├─> Job updated (status: approved, approved_at: now)
  └─> Project updated (status: delivered, if all jobs approved)

Notifications Triggered:
  ├─> Email to Translator: "Translation Approved - Job #456"
  │   ├─> QA score
  │   ├─> Positive feedback
  │   └─> Payment info (if applicable)
  ├─> Email to Client: "Translation Ready for Download"
  │   ├─> Project completion status
  │   └─> Download link
  └─> Notification to Client

Response:
  └─> Redirect to /projects/staff/<id>/
```

### Stage 8C: QA Rejection - Revisions Needed (Alternative Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 8C. QA REVIEWER REQUESTS REVISIONS                              │
└─────────────────────────────────────────────────────────────────┘

Staff Action:
  └─> Fills QA review form
      ├─> Score (0-5)
      ├─> Issues found (required)
      ├─> Detailed comments
      └─> Decision: REQUEST REVISIONS

API Endpoint: POST /projects/staff/job/<id>/reject/

Backend Processing:
  1. Create QARecord
     ├─> Reviewer, score, issues, comments
     └─> Decision: revisions_needed
  2. Update Job status: qa → in_progress
  3. Clear submitted_at (reset submission)
  4. Create RevisionRequest
     ├─> Link to Job
     ├─> Reason, details
     └─> Status: pending

Database Changes:
  ├─> QARecord created (decision: revisions_needed)
  ├─> Job updated (status: in_progress)
  ├─> RevisionRequest created
  └─> Notification created for translator

Notifications Triggered:
  ├─> Email to Translator: "Revisions Requested - Job #456"
  │   ├─> QA score
  │   ├─> Issues found
  │   ├─> Detailed feedback
  │   └─> Link to resubmit
  └─> Notification to Translator

Response:
  └─> Redirect to /projects/staff/<id>/

LOOP BACK TO STAGE 7C (Translator resubmits)
```

---

## Stage 9: Project Delivery

### Stage 9A: All Jobs Approved - Project Complete
```
┌─────────────────────────────────────────────────────────────────┐
│ 9A. ALL JOBS APPROVED - PROJECT DELIVERED                       │
└─────────────────────────────────────────────────────────────────┘

Automatic Trigger:
  └─> When last Job is approved

Backend Processing:
  1. Check all Jobs in Project
  2. If all Jobs.status == 'approved':
     ├─> Update Project status: in_progress → delivered
     ├─> Set delivered_at timestamp
     └─> Mark all delivery files as ready

Database Changes:
  ├─> Project updated (status: delivered, delivered_at: now)
  └─> JobDeliveryFile updated (sent_to_client: true)

Notifications Triggered:
  ├─> Email to Client: "Project Complete - Files Ready"
  │   ├─> Project summary
  │   ├─> All target languages completed
  │   ├─> Download links for all files
  │   └─> Request for feedback
  ├─> Email to PM: "Project Delivered - #123"
  └─> Notification to Client

Client Action:
  └─> Downloads translated files from dashboard
```

### Stage 9B: Client Downloads Files
```
┌─────────────────────────────────────────────────────────────────┐
│ 9B. CLIENT DOWNLOADS TRANSLATED FILES                           │
└─────────────────────────────────────────────────────────────────┘

Client Action:
  └─> Views project in Client Dashboard
      └─> Clicks "Download" for each file

API Endpoint: GET /projects/client/<id>/files/

Backend Processing:
  1. Verify client owns project
  2. Get all JobDeliveryFiles
  3. Generate signed URLs (if S3/Google Drive)
  4. Log download activity

Response:
  └─> File download or ZIP archive
```

### Stage 9C: Client Accepts Delivery (Happy Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 9C. CLIENT ACCEPTS DELIVERY                                     │
└─────────────────────────────────────────────────────────────────┘

Client Action:
  └─> Reviews translated files
      └─> Clicks "Accept Delivery"

API Endpoint: POST /projects/client/<id>/accept-delivery/

Backend Processing:
  1. Update Project status: delivered → completed
  2. Set completed_at timestamp
  3. Mark project as closed

Database Changes:
  ├─> Project updated (status: completed, completed_at: now)
  └─> Notification created for PM

Notifications Triggered:
  ├─> Email to Client: "Thank You - Project Completed"
  │   └─> Request for review/testimonial
  ├─> Email to PM: "Project Completed - #123"
  └─> Email to Translator: "Project Completed - Thank You"

Response:
  └─> Redirect to /accounts/dashboard/

END OF FLOW (Success!)
```

### Stage 9D: Client Requests Revision (Alternative Path)
```
┌─────────────────────────────────────────────────────────────────┐
│ 9D. CLIENT REQUESTS REVISION                                    │
└─────────────────────────────────────────────────────────────────┘

Client Action:
  └─> Reviews translated files
      └─> Finds issues
      └─> Clicks "Request Revision"
      └─> Fills revision request form
          ├─> Specific issues
          ├─> Affected files
          └─> Detailed explanation

API Endpoint: POST /projects/client/<id>/request-revision/

Backend Processing:
  1. Create RevisionRequest
     ├─> Link to Project
     ├─> Client description
     ├─> Affected files
     └─> Status: pending
  2. Update Project status: delivered → revision_requested
  3. Identify affected Jobs
  4. Update affected Jobs: approved → in_progress

Database Changes:
  ├─> RevisionRequest created
  ├─> Project updated (status: revision_requested)
  ├─> Jobs updated (status: in_progress)
  └─> Notification created for PM and Translator

Notifications Triggered:
  ├─> Email to PM: "Revision Requested - Project #123"
  │   ├─> Client feedback
  │   ├─> Affected files
  │   └─> Link to review
  ├─> Email to Translator: "Revision Requested - Job #456"
  │   ├─> Client feedback
  │   ├─> Specific issues
  │   └─> Link to resubmit
  └─> Email to Client: "Revision Request Received"

Response:
  └─> Redirect to /projects/client/<id>/

LOOP BACK TO STAGE 7C (Translator resubmits with revisions)
```

