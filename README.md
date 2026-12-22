# OfferFlow AI

A full-stack internship application management platform built with React, TypeScript, PostgreSQL, and Supabase.

## Overview

I built OfferFlow AI to make the internship application process easier to manage. Instead of tracking applications, resumes, and opportunities across different tools, the platform brings everything together in one dashboard.

The project focuses on full-stack development, database management, secure authentication, and building a useful application for students navigating internship applications.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, CSS
- **Backend Services:** Supabase
- **Database:** PostgreSQL
- **Authentication:** Supabase Auth
- **Security:** Row Level Security (RLS)
- **Deployment:** Vercel
- **Version Control:** Git, GitHub

## Key Features

- **Application Tracking:** Create, edit, delete, and organize internship applications.
- **Secure Authentication:** User registration, login, and logout through Supabase Auth.
- **Personalized Dashboard:** Each user has their own protected application workspace.
- **Dynamic Application Progress:** Interactive dashboard visualization showing application counts across different recruitment stages.
- **Application Analytics:** Automatically calculated application totals, response rates, interviews, and offers.
- **Real-Time Updates:** Dashboard statistics and progress bars update when application records change.
- **Database Management:** Store internship applications and resume metadata using PostgreSQL.
- **Row Level Security:** Supabase RLS policies restrict users to accessing their own records.
- **Resume Assistance:** Frontend-based tools for resume feedback and critique.
- **Outreach Drafting:** Tools to help prepare professional outreach messages.
- **Responsive Interface:** Dark mode and layouts that adapt to different screen sizes.

## Application Screenshots

<!-- Keep your existing GitHub screenshot Markdown here. -->
<img width="1467" height="796" alt="Screenshot 2026-12-22 at 9 23 16 AM" src="https://github.com/user-attachments/assets/b0293efa-7d1d-4cea-8688-9c8f05e6e4c2" />
<img width="1457" height="795" alt="Screenshot 2026-12-22 at 9 22 46 AM" src="https://github.com/user-attachments/assets/336a0f97-cfcb-43ab-b3d9-4bb7dc12eba2" />




## Dashboard and Analytics

OfferFlow AI provides a dashboard that summarizes internship application activity using actual records stored in Supabase.

### Application Progress

The Application Progress chart dynamically displays application counts across five statuses:

- Applied
- Online Assessment (OA)
- Interview
- Rejected
- Offer

Each bar's height is proportional to the number of applications in that status. Counts and visualizations automatically update when applications are added, edited, or deleted.

### Recruitment Metrics

The dashboard also calculates and displays:

- **Total Applications:** Number of tracked internship applications.
- **Response Rate:** Percentage of applications currently in OA, Interview, or Offer status.
- **Interviews:** Number of applications currently in the Interview stage.
- **Offers:** Number of applications currently marked as Offer.

All metrics use the user's current application records rather than hardcoded values.

Historical response-rate trends are not displayed because the database does not currently track individual response-event dates.

## Architecture and Security

OfferFlow AI uses React and TypeScript for the frontend, with Supabase providing authentication and PostgreSQL database services.

Each authenticated user has their own application data, identified through a unique `user_id`.

Supabase Row Level Security (RLS) policies restrict database access so users can only read, create, update, or delete their own records.

New users start with an empty dashboard, keeping their application information separate from other accounts.

The application also includes frontend-local tools for resume assistance and outreach drafting. These features are separate from the authentication and database infrastructure.

## Database Structure

The PostgreSQL database contains two primary tables:

- `applications` — Stores internship application information.
- `resumes` — Stores resume-related metadata.

Both tables include:

- `user_id` for user ownership
- Timestamps for record management
- Row Level Security policies for protected access

## Supabase Setup

1. Create a new Supabase project.

2. In the Supabase SQL editor, run [`supabase/schema.sql`](./supabase/schema.sql).

   If the tables already exist, also run the access grants from the bottom of the file:

   ```sql
   grant usage on schema public to anon, authenticated;
   grant select, insert, update, delete on table public.applications to authenticated;
   grant select, insert, update, delete on table public.resumes to authenticated;
   ```

3. In Supabase Auth settings, enable email/password registration and login.

4. Copy the frontend environment example:

   ```bash
   cp frontend/.env.example frontend/.env
   ```

5. Add your Supabase project credentials to `frontend/.env`:

   ```bash
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
   ```

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/moatazbayoumi757/OfferFlow-AI.git
   cd OfferFlow-AI
   ```

2. Navigate to the frontend directory:

   ```bash
   cd frontend
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local Vite URL displayed in the terminal.

## Vercel Deployment

1. Push the repository to GitHub.
2. Import the repository into Vercel.
3. Set the project root directory to `frontend`.
4. Configure the following environment variables:

   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

5. Keep the included [`vercel.json`](./vercel.json) configuration so `/auth` and `/app` routes resolve correctly when refreshing the page.

The application uses GitHub-connected deployment, allowing updates pushed to the production branch to trigger new Vercel deployments.

## Technical Highlights

### Full-Stack Development

Developed an internship management application using React, TypeScript, Supabase, and PostgreSQL, integrating frontend functionality with database services.

### Authentication and Data Security

Implemented Supabase authentication and PostgreSQL Row Level Security policies to protect user-specific application and resume records.

### Dynamic Dashboard Analytics

Built a data-driven dashboard that calculates application statistics and visualizes recruitment progress using dynamically updated status counts.

### Cloud Deployment

Deployed the application using Vercel, managing environment variables and application routing for a production environment.

### Database Design

Structured PostgreSQL tables for internship applications and resume metadata, supporting authenticated users and individual data ownership.

## Project Motivation

As a student applying to internships, I wanted a better way to keep track of applications and manage everything in one place.

Building OfferFlow AI allowed me to solve a problem I personally experienced while strengthening my skills in frontend development, databases, authentication, and cloud deployment.

## Future Improvements

- Expand application analytics and reporting.
- Improve resume feedback and outreach assistance features.
- Add additional application organization and filtering options.
- Introduce historical response tracking for more detailed recruitment analytics.
- Continue improving the dashboard and overall user experience.

## Author

**Moataz Bayoumi**

Data Science and Applied Mathematics — University of California, Berkeley

[LinkedIn](https://www.linkedin.com/in/moatazbayoumi)
