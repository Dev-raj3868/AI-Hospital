# AI Hospital Management System

A role-based healthcare management web application built with React, TypeScript, and Vite. It provides separate workspaces for medical officers and personnel, health-record views, appointment scheduling, document workflows, health insights, and an in-app health assistant.

> **Project status:** This repository contains a frontend/demo foundation. Authentication currently uses hard-coded demo users, and the chatbot uses predefined client-side responses. Do not treat the current demo as a production clinical system.

## Overview

The application presents different dashboard experiences based on the signed-in user's role:

- **Medical Officer:** dashboard, population analytics, AME management, health alerts, personnel/patient details, document upload, reports, and settings.
- **Personnel:** personal dashboard, AME scheduling, health records, AI health prediction interface, document upload, profile, and settings.
- **Shared experience:** responsive navigation, sidebar, notifications/toasts, and a chat-style health assistant with browser speech input/output support where available.

## Features

### Personnel workspace
- Personnel dashboard and profile
- Health records and health-status information
- AME appointment/schedule interface
- AI health-prediction interface
- Medical document upload and document-detail views
- Health data collection, progress, and vital display components
- Account settings

### Medical officer workspace
- Medical officer dashboard
- Population analytics and health-trend visualisations
- AME/personnel management
- Health alerts and reports
- Personnel and other-patient detail views
- Document upload and settings

### AI health assistant
- Chat-style assistant interface
- Predefined responses for appointments, health records, symptoms, documents, and navigation
- Optional browser speech recognition and text-to-speech, depending on browser support

**Important:** The current chatbot is rule-based, not a connected generative-AI service. Health prediction features are not a substitute for a qualified medical professional.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript |
| Build tooling | Vite 5, SWC |
| Styling | Tailwind CSS 3 |
| UI components | shadcn/ui-style components, Radix UI |
| Icons | Lucide React |
| Routing | React Router |
| Server state utilities | TanStack Query |
| Charts | Recharts |
| Forms and validation | React Hook Form, Zod, `@hookform/resolvers` |
| Backend integration package | Supabase JavaScript client |
| Notifications | Sonner and toast components |

## Project Structure

```text
AI-Hospital/
├── public/                       # Static assets
├── src/
│   ├── components/
│   │   ├── medical/              # Medical officer dashboard and tools
│   │   ├── personnel/            # Personnel dashboard and health workflows
│   │   ├── ui/                   # Reusable UI components
│   │   ├── Chatbot.tsx           # Health assistant interface
│   │   ├── Dashboard.tsx         # Role-based dashboard shell
│   │   ├── LoginPage.tsx         # Demo login interface
│   │   ├── Navbar.tsx
│   │   └── Sidebar.tsx
│   ├── contexts/
│   │   └── AuthContext.tsx       # Current demo authentication state
│   ├── integrations/
│   │   └── supabase/             # Supabase client and generated types
│   ├── pages/
│   │   ├── Index.tsx             # Authentication-based entry page
│   │   └── NotFound.tsx
│   ├── hooks/                    # Shared React hooks
│   ├── lib/                      # Utilities
│   ├── App.tsx                   # Providers and routes
│   └── main.tsx                  # Application entry point
├── supabase/
│   ├── config.toml
│   └── functions/
│       └── ai-health-prediction/ # Supabase Edge Function
├── index.html
├── package.json
├── tailwind.config.ts
└── vite.config.ts
```

## Prerequisites

- Node.js 18 or later
- npm
- Git

The repository includes `package-lock.json` and `bun.lockb`. The setup below uses npm.

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Dev-raj3868/AI-Hospital.git
cd AI-Hospital
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables

The project includes a Supabase client integration. For local configuration, create a `.env` file:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_or_publishable_key
```

Update `src/integrations/supabase/client.ts` to read the variables with `import.meta.env`, for example:
```ts
const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL;
const SUPABASE_PUBLISHABLE_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;
```

Do not expose a Supabase service-role key or private secret in frontend code. The current checked-in client file contains a project URL and a publishable/anonymous key. Rotate or replace credentials if they were not intended to be public, and ensure `.env` is ignored by Git.

### 4. Start the development server
```bash
npm run dev
```

Vite prints the local URL, usually `http://localhost:5173`.

### 5. Build and preview
```bash
npm run build
npm run preview
```

### 6. Run lint checks
```bash
npm run lint
```

## Demo Login

The current `AuthContext` implements mock authentication. Use either demo account:

| Role | Email | Password |
|---|---|---|
| Medical Officer | `dr.johnson@dockyard.com` | `password123` |
| Personnel | `john.smith@dockyard.com` | `password123` |

The login state is stored in browser `localStorage` under `healthapp_user`. These credentials are for local demonstration only. Replace this implementation with secure, server-validated authentication before deployment. Do not use the demo accounts to protect real patient information.

## Supabase

The repository includes a Supabase client integration in `src/integrations/supabase/`, project configuration in `supabase/config.toml`, and an Edge Function directory named `ai-health-prediction`.

The committed TypeScript database types currently describe no application tables. Configure the required database schema, access policies, and Edge Function secrets/dependencies in your Supabase project before relying on backend workflows. Review the Edge Function implementation and deployment requirements before deploying it.

## Available npm Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run build:dev` | Build using Vite development mode |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Security and Medical Disclaimer

This project is a software demonstration and is not certified for clinical use. Before handling real patient or employee health information:

- Implement production-grade authentication, role-based authorization, and session management.
- Enforce Supabase Row Level Security (RLS) and least-privilege access.
- Store sensitive files securely and validate uploads server-side.
- Keep secrets out of frontend bundles and source control.
- Add audit logging, backups, retention controls, and privacy/security reviews.
- Validate AI-generated output with qualified medical professionals.
- Do not use predictions or chatbot responses as diagnosis, treatment, or emergency guidance.

For emergencies, contact local emergency services or seek immediate professional care.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Make and test your changes.
4. Run `npm run lint` and `npm run build`.
5. Open a pull request describing the changes.

## License

No license is currently specified in this repository. Unless a license is added, the default copyright rules apply and reuse is not automatically permitted.

---

**Repository:** [Dev-raj3868/AI-Hospital](https://github.com/Dev-raj3868/AI-Hospital)