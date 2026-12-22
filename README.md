# OfferFlow AI

A full-stack internship application management platform built with React, TypeScript, PostgreSQL, and Supabase.

## Overview

I built OfferFlow AI to make the internship application process easier to manage. Instead of tracking applications, resumes, and opportunities across different tools, the platform brings everything together in one dashboard.

The project focuses on full-stack development, database management, secure authentication, and creating a simple, useful experience for students navigating internship applications.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, CSS
- **Backend Services:** Supabase
- **Database:** PostgreSQL
- **Authentication:** Supabase Auth
- **Security:** Row Level Security (RLS)
- **Deployment:** Vercel
- **Version Control:** Git, GitHub

## Key Features

- **Application Tracking:** Create, edit, delete, and manage internship applications.
- **Secure Authentication:** User registration, login, and logout through Supabase Auth.
- **Personalized Dashboard:** Each user has a protected workspace for managing applications.
- **Database Management:** Store internship applications and resume metadata using PostgreSQL.
- **Row Level Security:** Supabase RLS policies ensure users can access only their own records.
- **Resume Assistance:** Frontend-based tools for resume feedback and critique.
- **Outreach Drafting:** Tools to help prepare professional outreach messages.
- **Responsive Interface:** Dark mode and layouts that adapt to different screen sizes.

## Application Screenshots

<!-- Add screenshots of your application dashboard and features here. -->
<img width="1469" height="779" alt="Screenshot 2026-12-21 at 8 14 12 PM" src="https://github.com/user-attachments/assets/6f02cea5-0d11-4d1c-9ec3-7383c04c5883" />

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
   git clone https://github.com/moatazbayoumi757/offerflow-ai.git
   cd offerflow-ai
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

## Technical Highlights

### Full-Stack Development
Developed an internship management application using React, TypeScript, Supabase, and PostgreSQL, integrating frontend functionality with database services.

### Authentication and Data Security
Implemented Supabase authentication and PostgreSQL Row Level Security policies to protect user-specific application and resume records.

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
- Continue improving the dashboard and overall user experience.

## Author

**Moataz Bayoumi**

Data Science and Applied Mathematics — University of California, Berkeley

[LinkedIn](https://www.linkedin.com/in/moatazbayoumi)
