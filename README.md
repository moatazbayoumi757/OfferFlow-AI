
# OfferFlow AI

A full-stack internship application management platform built with React, TypeScript, PostgreSQL, and Supabase, featuring secure authentication, application tracking, dynamic analytics, and resume assistance tools.

## Overview

I built OfferFlow AI to make the internship application process easier to manage. Instead of tracking applications, resumes, and opportunities across multiple tools, the platform brings everything together in one dashboard.

The project combines full-stack development, relational database design, secure authentication, data visualization, and cloud deployment to create a practical application for students navigating internship recruiting.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, CSS |
| Backend Services | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Security | PostgreSQL Row Level Security (RLS) |
| Data Visualization | React, TypeScript, CSS |
| Cloud Deployment | Vercel |
| Version Control | Git, GitHub |

## Key Features

### Application Management

- Create, edit, delete, and organize internship applications.
- Track opportunities across Applied, Online Assessment, Interview, Rejected, and Offer stages.
- View company names, positions, application dates, locations, and recruitment statuses.
- Maintain individual application records in PostgreSQL.

### Dynamic Dashboard and Analytics

- Display application totals, response-stage percentages, interviews, and offers.
- Visualize application counts using dynamically scaled bar charts.
- Automatically recalculate dashboard statistics when application records change.
- Retrieve user-specific application data from Supabase rather than using hardcoded dashboard values.

### Authentication and Data Security

- Support email/password registration, login, and logout through Supabase Auth.
- Restrict application records to their authenticated owners using PostgreSQL Row Level Security.
- Associate each application and resume record with a unique `user_id`.
- Provide separate dashboards and application records for different accounts.

### Resume and Outreach Assistance

- Provide frontend-based resume feedback and critique tools.
- Offer resume and job-description matching assistance.
- Support drafting professional recruiter outreach messages.
- Organize these utilities within the application's AI Tools section.

These assistance features are separate from the authentication and database infrastructure. The project does not claim externally hosted LLM integration or model-training functionality.

### User Interface

- Responsive dashboard layout.
- Dark and light display modes.
- Application status indicators and interactive controls.
- Empty-state views for newly registered users.

## Application Screenshots
<img width="1467" height="796" alt="Screenshot 2026-12-22 at 9 23 16 AM" src="https://github.com/user-attachments/assets/9895a1a4-506d-4cda-92dc-16169e363b23" />
<img width="1457" height="795" alt="Screenshot 2026-12-22 at 9 22 46 AM" src="https://github.com/user-attachments/assets/b29dc9a4-2f2c-41f2-98e6-e0947b7cc753" />

### Internship Application Dashboard

The dashboard displays application totals, recruitment-stage statistics, a proportional status bar chart, and individual application records.

<!-- Paste your existing dashboard screenshot Markdown here. -->

### Resume and Outreach Tools

The assistance interface provides resume critique, job-description matching, and outreach drafting utilities.

<!-- Paste your existing AI Tools screenshot Markdown here. -->

## Dashboard and Analytics

OfferFlow AI calculates dashboard metrics using the authenticated user's current application records stored in Supabase.

### Application Progress

The Application Progress visualization groups applications into five recruitment stages:

1. Applied
2. Online Assessment (OA)
3. Interview
4. Rejected
5. Offer

Each bar represents the number of applications currently assigned to that stage. Bar heights scale proportionally, allowing users to compare recruitment outcomes.

Counts and visualizations recalculate after applications are created, edited, or deleted.

### Recruitment Metrics

| Metric | Description |
|---|---|
| Total Applications | Total number of tracked application records |
| Response Rate | Percentage currently in OA, Interview, or Offer |
| Interviews | Number of applications currently in Interview status |
| Offers | Number of applications currently in Offer status |

The displayed Response Rate is calculated as:

`(OA + Interview + Offer) / Total Applications × 100`

This is a current-stage response proxy, not a historical recruiter response rate. Applications that previously received responses but are now marked Rejected are not counted in this calculation.

Historical response-rate trends are not currently displayed because the database does not separately record response-event dates or recruitment-stage history.

## Architecture and Security

OfferFlow AI uses a React and TypeScript frontend connected to Supabase for authentication and PostgreSQL database operations.

### Application Architecture

```text
React + TypeScript Frontend
          |
          v
   Supabase Client
          |
     +----+----+
     |         |
     v         v
 Supabase   PostgreSQL
   Auth      Database
                |
                v
        Row Level Security
                |
                v
        User-Owned Records
```

### Database Design

The PostgreSQL database includes two primary tables:

- `applications`: Stores internship application records.
- `resumes`: Stores resume-related metadata.

Both tables use:

- `user_id` to associate records with authenticated users.
- Timestamps for record management.
- Row Level Security policies to restrict access based on record ownership.

### Data Access

Supabase Auth identifies the authenticated user, while PostgreSQL RLS policies enforce user-specific data access.

The application is designed so that users can manage only their own application and resume records.

New accounts begin with an empty dashboard instead of displaying another user's data.

## Local Setup

### Prerequisites

- Node.js and npm
- Git
- A Supabase account and project

### 1. Clone the Repository

```bash
git clone https://github.com/moatazbayoumi757/OfferFlow-AI.git
cd OfferFlow-AI
```

### 2. Configure Supabase

Create a Supabase project.

In the Supabase SQL Editor, run:

[`supabase/schema.sql`](./supabase/schema.sql)

For an existing database, confirm the required table privileges and Row Level Security policies are configured.

Enable email/password authentication in the Supabase Authentication settings.

### 3. Configure Environment Variables

Copy the frontend environment example:

```bash
cp frontend/.env.example frontend/.env
```

Update `frontend/.env` with your Supabase project credentials:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the Supabase publishable/anon key for the frontend. Never expose a service-role or other secret key in client-side code.

### 4. Install Dependencies

```bash
cd frontend
npm install
```

### 5. Start the Development Server

```bash
npm run dev
```

Open the local Vite URL displayed in your terminal.

## Vercel Deployment

OfferFlow AI is deployed using Vercel and connected to its GitHub repository.

### Deployment Configuration

1. Import the GitHub repository into Vercel.
2. Set the project's root directory to `frontend`.
3. Configure these environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Configure the included `vercel.json` for single-page application routing.
5. Deploy the application using the `main` branch.

The routing configuration allows application routes such as `/auth` and `/app` to resolve correctly when refreshed.

### Continuous Deployment

The Vercel project is connected to GitHub, allowing changes pushed to the production branch to trigger new deployments.

Application builds can be verified locally with:

```bash
npm run build
```

### Authentication URL Configuration

In Supabase Authentication settings, configure the deployed website URL and any required allowed redirect URLs.

For the current deployment, the production address is:

`https://offerflow-ai-jobs.vercel.app`

## Technical Highlights

### Full-Stack Development

Developed an internship management application using React, TypeScript, Supabase, and PostgreSQL, integrating frontend components with authenticated database operations.

### Database Design and Security

Structured relational tables for internship applications and resume metadata, using Supabase Auth and PostgreSQL Row Level Security to support individual data ownership.

### Dynamic Dashboard Analytics

Implemented data-driven dashboard metrics and proportional bar charts that update from current application records rather than hardcoded values.

### Cloud Deployment

Deployed the application through Vercel with GitHub-connected deployments, environment variable configuration, and client-side application routing.

### User Experience

Designed a responsive interface with dark and light modes, application management controls, recruitment-stage indicators, and integrated assistance tools.

## Project Motivation

As a student applying to internships, I wanted a better way to track opportunities and organize the application process.

Building OfferFlow AI allowed me to solve a problem I personally experienced while strengthening my skills in frontend development, database management, authentication, security, and cloud deployment.

## Future Improvements

- Expand application analytics and reporting.
- Track recruitment-stage transitions and response-event dates for accurate historical metrics.
- Improve resume feedback and outreach assistance features.
- Add advanced application filtering and organization.
- Continue improving accessibility and the overall user experience.
- Add automated tests for application workflows and user-specific database access.

## Author

**Moataz Bayoumi**

Data Science and Applied Mathematics  
University of California, Berkeley

[LinkedIn](https://www.linkedin.com/in/moatazbayoumi/)
