# Institutional Governance & AI Knowledge Base

> A role-aware institutional workspace for managing meetings, decisions, policies, institutional knowledge, and follow-up work—with AI-assisted transcription, summarisation, action extraction, and retrieval.

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Auth-3FCF8E?logo=supabase)](https://supabase.com/)
[![AI](https://img.shields.io/badge/AI-Gemini%20%7C%20Hugging%20Face-8E75B2)](https://ai.google.dev/)

---

## Contents

- [Project Overview](#project-overview)
- [Problem It Addresses](#problem-it-addresses)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Roles and Access Model](#roles-and-access-model)
- [How the System Works](#how-the-system-works)
- [AI and Knowledge Retrieval](#ai-and-knowledge-retrieval)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Database Model](#database-model)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Supabase Setup](#supabase-setup)
- [Run and Validate](#run-and-validate)
- [Deployment](#deployment)
- [Security](#security)
- [Current Scope and Notes](#current-scope-and-notes)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)

## Project Overview

Institutional Governance & AI Knowledge Base is a web-based platform designed to bring important institutional workflows into one structured system. It provides a shared place to create and manage meetings, maintain minutes and decisions, assign action items, coordinate institutional events, manage policies, and search institutional knowledge.

The platform combines a permission-aware application with AI services. Meeting recordings can be submitted for transcription and AI-assisted processing. The resulting transcript, summary, and extracted actions can be reviewed through the meeting workflow. Institutional content can also be chunked, embedded, and retrieved through semantic and lexical search for use by the knowledge assistant.

The goal is to make institutional information easier to organise, find, review, and act on while retaining role-based access and an auditable data model.

## Problem It Addresses

Institutional information is often spread across emails, documents, meeting recordings, spreadsheets, and individual workspaces. This can make it difficult to:

- Find the latest approved meeting minutes or policy.
- Track decisions, owners, due dates, and completion status.
- Follow a consistent review and approval process.
- Search across institutional records without manually opening many documents.
- Maintain visibility into who performed important actions.

This project brings these workflows together in a single application and adds AI-assisted processing and retrieval where it can reduce manual effort.

## Objectives

1. Centralise meeting, policy, event, decision, and action-item records.
2. Support a structured meeting lifecycle with review and publication states.
3. Convert meeting media into searchable transcripts and concise summaries.
4. Extract follow-up actions and associate them with responsible users and due dates.
5. Provide institutional search and a retrieval-augmented assistant.
6. Enforce access through authenticated roles and database-level Row Level Security (RLS).
7. Maintain audit records for important application activity.

## Key Features

### 1. Role-based institutional workspace

The application defines five roles: Super Admin, Meeting Secretary, Faculty / Officer, Member, and Auditor. Access to records and privileged operations is controlled through server-side checks and Supabase RLS policies.

### 2. Meeting management

- Create and manage meeting records.
- Store meeting date, location, type, status, creator, and assigned approver.
- Maintain participant records and attendance status.
- Track meetings through Draft, Transcribed, Pending Approval, and Published states.

### 3. AI-assisted meeting processing

The meeting-media workflow is designed to process uploaded recordings through transcription and AI analysis:

- Store meeting media in the private `meeting-media` Supabase Storage bucket.
- Transcribe audio using the configured Whisper worker.
- Generate an AI summary.
- Extract decisions and action items.
- Save meeting knowledge for later retrieval.
- Move the meeting into the Pending Approval stage for review.

AI processing depends on the relevant provider credentials and worker configuration. Generated outputs should be reviewed by authorised users before they are treated as official institutional records.

### 4. Minutes and approval workflow

Meeting minutes store the raw transcript, summary, version, and approval state. The schema supports versioned minutes and an explicit approval flag, while the meeting status tracks the wider workflow.

### 5. Decisions and action tracking

Decisions can be linked to a meeting and its minutes. Each decision record can contain the decision text, action item, assignee, due date, and status (Pending, In Progress, or Completed).

### 6. Institutional calendar and events

The application includes calendar and event areas for institutional scheduling. Event records contain a title, start and end time, description, and location. The repository also includes meeting invitation and reminder modules.

### 7. Policy management

Policy records support content, version, effective date, updater, and lifecycle states: Draft, Under Review, Approved, and Archived. Approved policies are available under the policy-read access rules.

### 8. Institutional search and AI assistant

The knowledge layer stores text chunks and vector embeddings for meeting, policy, and event content. The database exposes a hybrid-search function that combines vector similarity with PostgreSQL full-text search. The assistant can use retrieved institutional context to answer user questions; access policies are applied to the underlying knowledge records.

### 9. User and administration areas

The protected application includes areas for users, administration, reports, notifications, delegated tasks, and personal workspace. The visible routes and available actions depend on the authenticated user's permissions and the configured services.

### 10. Audit trail and data protection

The database includes audit-log records containing the actor, action, target, change payload, and timestamp. Row Level Security is enabled on the core application tables, with policies defining which roles and users can read or modify records.

## Roles and Access Model

| Role | Intended responsibility |
|---|---|
| **Super Admin** | Platform-level administration and privileged access. |
| **Meeting Secretary** | Meeting coordination, participant management, and meeting workflow operations. |
| **Faculty / Officer** | Institutional participation, review, and permitted record updates. |
| **Member** | Access to information permitted for a regular institutional member. |
| **Auditor** | Read access to audit-related information and permitted oversight records. |

The role names are defined in the database enum. Actual access is enforced by the application and database policies; do not assume every role has identical access. Review the RLS migration before changing permissions.

## How the System Works

### A. User access

1. An administrator creates or provisions a user in Supabase Authentication.
2. A matching application profile is created in `public.users` with the same UUID, email, role, and department.
3. The user signs in through the application.
4. The application resolves the user's profile and role.
5. Protected routes and database operations apply role-aware access checks.

### B. Meeting-to-minutes workflow

1. An authorised user creates a meeting and adds its basic details.
2. Participants can be associated with the meeting.
3. The meeting recording is uploaded to the private meeting-media storage bucket.
4. The processing workflow sends the media to the configured transcription service.
5. AI services produce a transcript-based summary and identify potential decisions or action items.
6. The application stores the generated meeting information and extracted follow-up data.
7. The meeting enters **Pending Approval** so the authorised reviewer can check the generated content.
8. Once reviewed and approved/published through the available workflow, the meeting information can be accessed according to the configured policies.

> AI-generated transcripts, summaries, and extracted actions are suggestions for review; they should not replace human verification.

### C. Knowledge ingestion and question answering

1. Eligible institutional content (such as meeting, policy, or event text) is prepared as text.
2. Text is split into smaller chunks for retrieval.
3. Embeddings are generated for the chunks and stored in the `embeddings` table.
4. A user's question is processed for retrieval.
5. Hybrid search combines semantic vector similarity and lexical full-text matching.
6. Retrieved content is used as context for the assistant's response.
7. Results remain subject to the database access model.

### D. Policy lifecycle

1. An authorised user creates or updates a policy.
2. The policy is maintained with a version and status.
3. It can move through Draft, Under Review, Approved, and Archived states.
4. Approved policy content is exposed according to the policy RLS rules.

## AI and Knowledge Retrieval

The repository is configured for a provider-based AI setup:

- **Gemini** is the preferred provider when `GEMINI_API_KEY` is configured.
- **Hugging Face** is available as a fallback/provider option using its configured token and model settings.
- **Whisper worker** is the configured transcription service endpoint.
- **OpenAI** credentials are optional for embedding-related functionality and compatible AI paths present in the codebase.

The Supabase migration defines `embeddings.embedding` as a 1536-dimensional vector and creates a hybrid search function using cosine distance plus PostgreSQL full-text ranking. Ensure the embedding model used to write vectors produces the dimension expected by the schema.

## Architecture

```mermaid
flowchart TD
    U[Institutional users] --> UI[Next.js App Router UI]
    UI --> AUTH[Supabase Auth]
    UI --> API[Next.js API routes]
    API --> RBAC[Role and permission checks]
    RBAC --> DB[(Supabase PostgreSQL)]
    DB --> RLS[Row Level Security]
    API --> STORE[Supabase Storage]
    STORE --> MEDIA[Meeting media]
    MEDIA --> WHISPER[Whisper transcription worker]
    WHISPER --> AI[AI analysis provider]
    AI --> MINUTES[Transcript, summary, decisions, actions]
    MINUTES --> DB
    DB --> VEC[pgvector embeddings]
    API --> SEARCH[Hybrid retrieval]
    SEARCH --> VEC
    SEARCH --> ASSIST[AI knowledge assistant]
```

This diagram describes the primary system flow at a conceptual level. Individual routes and providers are implemented in the repository and depend on environment configuration.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 14 App Router, React 18, TypeScript |
| Styling and UI | Tailwind CSS, Lucide React, reusable React components |
| Backend | Next.js route handlers / server-side application logic |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth, `@supabase/ssr`, Supabase JS |
| Database access / generation | Prisma 6 and Prisma Client |
| Retrieval | pgvector, PostgreSQL full-text search |
| AI integrations | Google GenAI SDK, OpenAI SDK, Hugging Face-compatible endpoints |
| Transcription | Configurable self-hosted Whisper worker |
| Email | Nodemailer / Gmail SMTP configuration |
| Validation | Zod |
| Testing | Vitest |
| Deployment target | Vercel (with separately hosted Supabase and transcription worker) |

## Repository Structure

The repository is organised around the Next.js application, reusable components, AI services, shared libraries, database configuration, and tests.

```text
.
├── ai/                    # AI and knowledge-processing modules
├── app/
│   ├── (auth)/             # Login and password-related pages
│   ├── (protected)/        # Authenticated application areas
│   └── api/                # Server API routes
├── components/             # Reusable UI and workflow components
├── lib/                    # Shared auth, permissions, scheduling and utilities
├── prisma/                 # Prisma schema/client configuration
├── public/                 # Static assets
├── scripts/                # Project scripts
├── supabase/
│   └── migrations/         # Database schema, indexes, functions and RLS
├── tests/                  # Automated tests
├── middleware.ts           # Request/session middleware
├── package.json
└── README.md
```

Protected application areas include dashboard, meetings, calendar, events, policies, search, assistant, delegated tasks, reports, notifications, users, and administration.

## Database Model

The initial governance migration creates the following core tables:

| Table | Purpose |
|---|---|
| `users` | Application profile, role, and department linked to Supabase Auth. |
| `meetings` | Meeting details, lifecycle status, creator, and approver. |
| `participants` | Meeting participants and attendance status. |
| `minutes` | Transcript, summary, version, and approval flag. |
| `decisions` | Decisions, action items, assignees, due dates, and progress status. |
| `events` | Institutional event schedule and location details. |
| `policies` | Policy content, version, status, and effective date. |
| `audit_logs` | User activity and record-change metadata. |
| `embeddings` | Chunked knowledge content, pgvector embeddings, and metadata. |

The migration also defines database enums, indexes, helper functions, the `hybrid_search` function, RLS policies, and a private `meeting-media` storage bucket.

## Getting Started

### Prerequisites

- Node.js **22.x** (the version declared in `package.json`).
- npm.
- A Supabase project.
- AI provider credentials for the AI features you intend to use.
- A deployed or locally running Whisper worker for meeting transcription.

### 1. Clone the repository

```bash
git clone https://github.com/akshatjaiswal875-sudo/institutional-governance-ai_.git
cd institutional-governance-ai_
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create your local environment file

On macOS/Linux:

```bash
cp .env.example .env.local
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Add your own credentials to `.env.local`. Never commit this file.

### 4. Configure Supabase

Follow the [Supabase Setup](#supabase-setup) instructions below. The application profile in `public.users` must match the UUID of the corresponding Supabase Auth user.

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). If your local configuration or command uses a different port, use the URL printed by Next.js in the terminal.

## Environment Configuration

Copy `.env.example` and fill in only the credentials required by the services you enable.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable/anonymous client key. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Legacy/alternate anonymous client key if required by the configured client. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only elevated Supabase key. Never expose to the browser. |
| `GEMINI_API_KEY` | Google AI Studio key for Gemini. |
| `GEMINI_MODEL` | Gemini model identifier. |
| `AI_PRIMARY_PROVIDER` | Optional provider preference, such as `gemini` or `huggingface`. |
| `HUGGINGFACE_API_KEY` | Hugging Face access token for configured hosted models. |
| `HUGGINGFACE_MODEL` | General Hugging Face model identifier. |
| `HUGGINGFACE_SUMMARY_MODEL` | Model identifier used for summarisation. |
| `HUGGINGFACE_ANSWER_MODEL` | Model identifier used for answers. |
| `WHISPER_WORKER_URL` | URL of the transcription worker endpoint (ending in `/transcribe`). |
| `WHISPER_WORKER_TOKEN` | Shared secret used to authenticate requests to the worker. |
| `OPENAI_API_KEY` | Optional OpenAI API key for supported embedding/AI operations. |
| `OPENAI_EMBEDDING_MODEL` | Embedding model name; the schema expects 1536 dimensions. |
| `OPENAI_CHAT_MODEL` | Optional chat model override. |
| `GMAIL_SMTP_USER` | Gmail account used for SMTP email. |
| `GMAIL_SMTP_APP_PASSWORD` | Gmail app password for SMTP. |
| `NEXT_PUBLIC_SITE_URL` | Public application URL used in links and invitations. |
| `NEXT_PUBLIC_APP_URL` | Application URL used by client-side configuration. |

**Security:** variables prefixed with `NEXT_PUBLIC_` are exposed to browser code. Keep service-role keys, AI tokens, SMTP passwords, and worker secrets server-side only.

## Supabase Setup

1. Create a project in [Supabase](https://supabase.com/).
2. Open the project's **SQL Editor**.
3. Run the migration:
   `supabase/migrations/001_governance.sql`.
4. In **Authentication**, create or invite users using the authentication method configured for your deployment.
5. For each Auth user, create a matching row in `public.users` using exactly the same UUID. For example:

   ```sql
   insert into public.users (id, email, role, department)
   select id, email, 'Super Admin', 'Administration'
   from auth.users
   where email = 'you@example.com'
   on conflict (id) do update
   set email = excluded.email,
       role = excluded.role,
       department = excluded.department;
   ```

6. Set the Supabase URL and publishable key in `.env.local`.
7. Keep `SUPABASE_SERVICE_ROLE_KEY` in server-side environment settings only.
8. Configure Storage and authentication redirect URLs for your local and deployed domains.

> Do not assign the Super Admin role to ordinary accounts. Use the least-privilege role that fits each person's responsibility.

## Run and Validate

Available scripts from `package.json`:

```bash
npm run dev             # Start the local Next.js development server
npm run build           # Generate Prisma Client and build the application
npm run start           # Start the production Next.js server
npm run typecheck       # Run TypeScript type checking
npm test                # Run the Vitest test suite
npm run prisma:generate # Generate Prisma Client
npm run prisma:validate # Validate the Prisma schema
```

The repository includes automated tests for areas such as IDs, meeting permissions, scheduling, and upcoming events. Run the relevant checks after changing application logic or database policies.

## Deployment

The application can be deployed to Vercel, with Supabase and the transcription worker configured as separate services.

1. Import the GitHub repository into Vercel.
2. Add the required environment variables in **Project Settings → Environment Variables**.
3. Ensure production Supabase schema migrations have been applied.
4. Set `NEXT_PUBLIC_SITE_URL` to the deployed application URL.
5. Add the production domain to Supabase Auth Site URL and redirect URL settings.
6. Configure the Whisper worker URL and shared token if meeting transcription is enabled.
7. Deploy and verify login, role access, meeting creation, storage upload, email configuration, and AI processing in the production environment.

Do not assume that adding an environment variable alone enables a feature: the corresponding external service must also be deployed and reachable.

## Security

Security controls represented in the repository include:

- Supabase Authentication for user identity.
- Five application roles and role-aware server checks.
- Row Level Security enabled on core database tables.
- Policies controlling access to meetings, participants, minutes, decisions, events, policies, audit logs, and embeddings.
- A private meeting-media storage bucket.
- Server-only handling of privileged service credentials.
- Audit-log schema for recording important actions.

Before production use, review policies against your institution's requirements, test access with accounts for every role, rotate secrets when needed, and ensure backups and retention practices are in place.

## Current Scope and Notes

- The README documents the implementation and configuration found in this repository; individual features can still require external credentials, provider availability, or deployment configuration.
- The AI assistant and retrieval workflow depend on indexed content being available. A newly created record is not automatically searchable unless its content has been processed and embedded by the relevant ingestion flow.
- The migration defines a 1536-dimensional vector column. Embedding model dimensions must match it.
- Large meeting recordings may need chunking or transcoding before transcription. The worker and provider may impose upload-size and processing limits.
- This repository does not include production secrets. Configure all integrations in your own environment.

## Future Enhancements

Potential next steps for the project include:

- More detailed analytics for meeting outcomes and action-item completion.
- Stronger automated evaluation of retrieval relevance and answer citations.
- Expanded media preprocessing for long recordings and additional file formats.
- More granular configurable approval chains and institutional departments.
- Additional integration tests for end-to-end role workflows and AI processing.
- Operational monitoring for background jobs, notifications, and AI provider failures.

## Contributing

1. Fork the repository.
2. Create a focused branch for your change.
3. Keep role checks and RLS policies aligned when changing data access.
4. Add or update tests for changed workflows.
5. Run `npm run typecheck` and `npm test` before opening a pull request.
6. Describe configuration or migration changes clearly in the pull request.

---

**Repository:** [institutional-governance-ai](https://github.com/akshatjaiswal875-sudo/institutional-governance-ai_)  
