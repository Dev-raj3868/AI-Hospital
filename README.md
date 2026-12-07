# Panchakarma Management System
### Smart Digital Platform for Panchakarma Therapy Management | Smart India Hackathon (SIH) 2025

A patient-centric digital platform concept designed to modernize Panchakarma therapy operations through therapy scheduling, patient communication, progress tracking, and practitioner workflows. This project is aligned with the SIH 2025 problem statement for dedicated Panchakarma Management Software.

> **Implementation note:** The repository currently contains a React/TypeScript healthcare dashboard prototype with medical-officer and personnel workspaces, health records, charts, document workflows, and a demo assistant. Panchakarma-specific scheduling, notification channels, and feedback workflows below describe the target SIH solution scope; do not assume they are fully implemented until verified in the application and connected services.

## 1. SIH 2025 Problem Statement
### Background

Panchakarma is gaining global recognition for detoxification, rejuvenation, and chronic disease management. Its growing adoption contributes to the expansion of the Ayurveda sector, with the SIH problem statement highlighting a projected USD 16 billion Ayurveda market by 2026. However, many Panchakarma centres lack dedicated management software, resulting in:

- Inefficient manual scheduling and documentation.
- Inconsistent therapy quality and delivery across centres.
- Limited digital patient management and continuity of care.
- Difficulty communicating procedure-specific precautions.
- Limited visibility into therapy progress, patient feedback, and recovery milestones.

Advances in healthcare IT and digital therapeutics create an opportunity to combine the authenticity of traditional Panchakarma practice with the efficiency of modern digital systems.

### Problem to Solve

Develop dedicated Panchakarma Management Software that helps patients and practitioners plan and manage therapy sessions, receive timely pre- and post-procedure instructions, monitor progress, and communicate feedback throughout the treatment journey.

## 2. Proposed Solution

The proposed platform centralizes the Panchakarma care journey—from patient registration and therapy planning to session completion, precautions, feedback, and recovery tracking.

### Core objectives
- Digitize patient and therapy records.
- Simplify therapy scheduling for patients and practitioners.
- Send timely, configurable reminders and precaution instructions.
- Improve visibility into session status and treatment progress.
- Capture patient-reported symptoms, side effects, and improvements.
- Help practitioners review therapy plans and precautions using patient feedback.
- Support consistent, traceable workflows across Panchakarma centres.

## 3. Key Features and Modules
### A. Automated Therapy Scheduling
- Create and maintain patient therapy plans.
- Schedule, reschedule, and view upcoming therapy sessions.
- Provide practitioners with a consolidated schedule.
- Let patients view upcoming sessions and relevant instructions.
- Track session status: scheduled, completed, rescheduled, or cancelled.
- Help prevent scheduling conflicts and missed sessions.

### B. Pre- and Post-Procedure Notification System
- Send reminders before scheduled therapy sessions.
- Share practitioner-approved pre-procedure precautions.
- Send post-procedure care instructions after a session.
- Remind patients about follow-up sessions and recovery check-ins.
- Support configurable channels: in-app notifications, SMS, and email.
- Maintain notification history and delivery status.

Precaution content must be configured and approved by qualified practitioners. The software must not independently prescribe or alter medical instructions.

### C. Real-Time Therapy Tracking
- Display each patient's therapy plan and completed/upcoming sessions.
- Let practitioners update session progress.
- Show treatment milestones and recovery check-ins.
- Give patients a clear view of their therapy journey.
- Highlight pending sessions and feedback requiring practitioner review.

### D. Visualization and Progress Analytics
- Use charts and progress indicators to summarize patient-reported changes over time.
- Visualize session completion and therapy-plan progress.
- Display trends from patient feedback and recorded observations.
- Help practitioners review progress across an individual treatment plan.

Visualizations should distinguish patient-reported information from clinically assessed measurements. They must not imply a diagnosis or guaranteed treatment outcome.

### E. Integrated Patient Feedback Loop
- Allow patients to submit feedback after each therapy session.
- Capture symptoms, discomfort, side effects, and perceived improvements.
- Associate feedback with the relevant therapy session.
- Flag feedback for practitioner review.
- Let practitioners decide whether schedules or precaution plans need adjustment.
- Preserve a history of changes for continuity and accountability.

### F. Patient and Practitioner Workspaces
**Patient workspace**
- View profile and therapy history.
- View upcoming and completed sessions.
- Receive pre- and post-procedure precautions.
- Track progress and recovery milestones.
- Submit session feedback and report concerns.

**Practitioner workspace**
- View patient information and therapy schedules.
- Create and manage therapy plans and sessions.
- Record session completion and practitioner observations.
- Select or configure approved precaution instructions.
- Review patient feedback and progress visualizations.
- Follow up on alerts or feedback requiring attention.

**Centre administrator workspace (proposed)**
- Manage centre users and practitioner access.
- Maintain therapy/service information and operating schedules.
- Review centre-level appointment and activity summaries.
- Manage notification preferences and operational settings.

## 4. Typical User Workflow
1. **Patient registration:** Create a patient profile and record relevant information with appropriate consent.
2. **Consultation and therapy planning:** A qualified practitioner assesses the patient and prepares the therapy plan.
3. **Session scheduling:** The practitioner or authorized staff schedules sessions; the patient can view the plan.
4. **Pre-session reminder:** The system sends the approved date, time, and pre-procedure precautions through the selected channel.
5. **Therapy session:** The practitioner conducts the session and updates its status and relevant notes.
6. **Post-session instructions:** The system shares approved post-procedure precautions and follow-up guidance.
7. **Patient feedback:** The patient reports symptoms, side effects, or improvements after the session.
8. **Progress review:** The practitioner reviews feedback and progress visualizations and makes clinically appropriate changes.
9. **Ongoing care:** The platform updates the therapy timeline and schedules subsequent sessions or follow-ups.

## 5. Expected Outcomes
- Reduced manual effort in scheduling and documentation.
- Fewer missed sessions through reminders and clear schedules.
- More consistent communication of practitioner-approved precautions.
- Better visibility into therapy progress for patients and practitioners.
- Faster identification and review of patient-reported concerns.
- Improved continuity, traceability, and patient engagement.

## 6. Technology Stack
| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript |
| Build tool | Vite 5 with SWC |
| Styling | Tailwind CSS 3 |
| UI primitives | Radix UI and shadcn/ui-style components |
| Routing | React Router |
| Data/state utilities | TanStack Query |
| Charts | Recharts |
| Forms and validation | React Hook Form, Zod |
| Backend integration | Supabase JavaScript client |
| Notifications/toasts | Sonner and toast components |

**Integration-dependent capabilities:** Persistent patient and therapy data, secure role-based access, scheduled notification delivery, and SMS/email providers require backend schema, policies, secrets, and service configuration. A client library or UI component alone does not mean an integration is operational.

## 7. Repository Structure
```text
AI-Hospital/
├── public/                       # Static assets
├── src/
│   ├── components/
│   │   ├── medical/              # Medical officer dashboard and health tools
│   │   ├── personnel/            # Personnel dashboard and health workflows
│   │   ├── ui/                   # Reusable UI components
│   │   ├── Chatbot.tsx           # Assistant interface
│   │   ├── Dashboard.tsx         # Dashboard shell
│   │   ├── LoginPage.tsx         # Demo login interface
│   │   ├── Navbar.tsx
│   │   └── Sidebar.tsx
│   ├── contexts/                 # Authentication context
│   ├── integrations/supabase/    # Supabase client and database types
│   ├── pages/                    # Application pages
│   ├── hooks/                    # Shared React hooks
│   ├── lib/                      # Utilities
│   ├── App.tsx                   # Providers and routes
│   └── main.tsx                  # Application entry point
├── supabase/
│   ├── config.toml
│   └── functions/
│       └── ai-health-prediction/ # Supabase Edge Function
├── package.json
├── tailwind.config.ts
└── vite.config.ts
```

## 8. Getting Started
### Prerequisites
- Node.js 18 or later
- npm
- Git

### 1. Clone the repository
```bash
git clone https://github.com/Dev-raj3868/AI-Hospital.git
cd AI-Hospital
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure Supabase
Create a .env file in the project root:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_or_publishable_key
```

The Supabase client currently has its project URL and publishable/anonymous key defined in src/integrations/supabase/client.ts. For environment-based configuration, update it to use import.meta.env:
```ts
const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL;
const SUPABASE_PUBLISHABLE_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;
```

Never put a Supabase service-role key or private secret in frontend code. Ensure .env is excluded from version control. Configure database tables, Row Level Security policies, and Edge Function settings before connecting real patient data.

### 4. Run the development server
```bash
npm run dev
```
Open the local URL printed by Vite, typically http://localhost:5173.

### 5. Build and preview
```bash
npm run build
npm run preview
```

### 6. Lint
```bash
npm run lint
```

## 9. Demo Login

The current application authentication is mock/demo authentication implemented in src/contexts/AuthContext.tsx.
| Role | Email | Password |
|---|---|---|
| Medical Officer | dr.johnson@dockyard.com | password123 |
| Personnel | john.smith@dockyard.com | password123 |

Demo user state is stored in browser localStorage under healthapp_user. These credentials are for demonstration only and must not be used for real patient records or a public production deployment.

## 10. Current Implementation Status

The repository is an evolving prototype. Existing code includes role-oriented medical/personnel dashboards, health-related components, chart components, document workflows, a demo login flow, a client-side assistant, and a Supabase client/Edge Function scaffold.

The SIH solution scope includes Panchakarma-specific therapy-plan management, patient/practitioner scheduling, configurable in-app/SMS/email notifications, real-time session tracking, progress visualization, and a patient feedback loop. Treat these as target capabilities until each is implemented, connected to persistent data, and tested end to end.

## 11. Privacy, Safety, and Clinical Disclaimer

This project is not a certified medical device or a substitute for professional clinical judgment. Panchakarma plans and precautions must be determined or approved by qualified practitioners. Before real-world deployment:
- Implement secure authentication and server-enforced role-based authorization.
- Apply Supabase Row Level Security and least-privilege access to patient data.
- Obtain and record appropriate patient consent.
- Protect sensitive health information in transit and at rest.
- Secure document uploads and validate files server-side.
- Use approved, configurable notification templates and protect message contents.
- Maintain audit logs for access, therapy-plan changes, and clinical records.
- Provide escalation paths for reported side effects or urgent concerns.
- Test scheduling, reminders, delivery failures, access controls, backups, and recovery.
- Review applicable healthcare, privacy, and data-protection requirements.

Do not use automated notifications, charts, or patient feedback summaries as a diagnosis or replacement for practitioner review. Patients with urgent or severe symptoms should seek appropriate medical care.

## 12. Future Enhancements
- Multi-centre and multi-branch support.
- Patient self-service booking requests and practitioner approval workflows.
- Calendar synchronization and conflict-aware scheduling.
- Notification delivery tracking, retry handling, and patient channel preferences.
- Practitioner-approved precaution template library by therapy and treatment stage.
- Patient progress timelines and configurable recovery milestones.
- Feedback triage and practitioner follow-up queues.
- Reports for centre operations and therapy completion trends.
- Localization for regional languages and accessible patient interfaces.

## 13. Contributing
1. Fork the repository.
2. Create a feature branch: git checkout -b feat/your-feature.
3. Make and test your changes.
4. Run npm run lint and npm run build.
5. Open a pull request describing your changes.

## License
No license is currently specified in this repository. Unless a license is added, the default copyright rules apply and reuse is not automatically permitted.

---
**Project repository:** https://github.com/Dev-raj3868/AI-Hospital
**Challenge:** Smart India Hackathon 2025 — Panchakarma Management Software