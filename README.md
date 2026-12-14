<div align="center">
  <h1>Roomora Concierge</h1>
  <p><strong>AI-assisted student living, from finding a stay to managing everyday needs.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-7-3178c6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white" alt="Node.js and Express" />
    <img src="https://img.shields.io/badge/Firebase-Authentication-ffca28?logo=firebase&logoColor=222" alt="Firebase Authentication" />
    <img src="https://img.shields.io/badge/Gemini-AI%20integration-4285f4?logo=googlegemini&logoColor=white" alt="Gemini AI integration" />
  </p>
  <p>
    <em>Roomora finds stays. Roomora Concierge helps students take the next step.</em>
  </p>
</div>

---

## Overview

**Roomora Concierge** is a student-living assistance platform designed to bring accommodation discovery and related student services into one place. Instead of making students search across multiple services, Roomora combines stay discovery, accommodation comparison, visit requests, meal services, local dining information, healthcare assistance, and career guidance in a single web application.

The platform also includes an AI-assisted concierge experience. A student can describe a goal in natural language, such as finding a room within a budget, checking its details, arranging a visit, or finding nearby mess services. Roomora converts the request into a sequence of backend tasks, displays the execution trace, and pauses selected sensitive actions for user approval.

The repository is a **working prototype**. It combines implemented application flows with seeded sample data and simulated external transactions. The integration boundaries are documented below so that reviewers can distinguish current functionality from future production integrations.

## Product modules

### 1. Student entry and authentication

- Separate student and administrator entry points.
- Student registration and sign-in using Firebase Email/Password Authentication.
- Email verification and password-reset flows through Firebase Authentication.
- Student profile area for personal details and career-counselling information.

### 2. Accommodation discovery

- Browse student PGs, hostels, and other accommodation listings.
- Filter by locality, monthly rent, room type, gender preference, furnishing, and selected amenities.
- Sort listings by relevance, price, distance, and availability.
- View rent, deposit, maintenance, amenities, house rules, host details, availability, and verification status.
- Review the listing's fair-rent assessment and distance estimates to nearby campuses.
- Save properties to a shortlist and compare up to three listings.
- Open available map links and submit property visit requests.
- Report a listing when information appears incorrect or suspicious.

### 3. AI Concierge and task orchestration

The concierge accepts a natural-language goal and turns it into structured subtasks. Its backend tool registry includes operations for:

- Searching and comparing accommodation listings.
- Retrieving property details and verification information.
- Calculating campus-distance estimates.
- Checking visit slots and creating visit requests.
- Finding student mess and tiffin services.
- Creating vacancy-watch preferences.
- Preparing selected booking or meal-order actions for approval.

The interface displays a task trace with statuses and explanations. Selected sensitive tasks can pause at a **human approval gate** before the workflow is marked complete.

Two chat options are present in the concierge area:

- **Gemini chat:** uses the Google GenAI SDK when `GEMINI_API_KEY` is configured; the backend also contains a rule-based fallback for the general Roomora chat.
- **n8n Cloud chatbot:** sends chat requests to the configured n8n webhook through the Express backend proxy, with a direct browser fallback in the current client implementation.

> The task engine currently works against the application's own seeded/local data and simulated actions. An approval screen is not evidence that a real payment, escrow transfer, SMS, WhatsApp message, or external booking has occurred.

### 4. Student Hub and Vacancy Watch

- Review saved stays, visit requests, and booking records.
- Create vacancy-watch preferences using a target locality, rent limit, room type, and amenities.
- Enable, pause, or delete a watch.

The current backend stores watch preferences and calculates an initial match count. A continuously running matching worker and push/email notification service are not included in this repository yet.

### 5. Student mess and tiffin services

- Browse mess and tiffin providers.
- Review meal plans, sample menus, food preferences, prices, delivery information, and operating hours.
- Submit a monthly-plan or single-meal order request.
- Provide a dedicated mess-administrator dashboard for editing provider details, meal plans, menus, and order statuses.

### 6. Fooding and local dining

- Explore a separate directory of restaurants, cafes, dhabas, and other dining options.
- View cuisine, category, contact, price range, opening-hours, and location information where present in the data.
- Open supported Google Maps links for directions.

The bundled fooding dataset is focused on **Balasore**. It is separate from the student mess/tiffin module.

### 7. Healthcare and SOS

- View the emergency-support interface and listed pharmacy information.
- Open the device dialer to call India's emergency number **112**.
- Submit the prototype's ambulance-request and medicine-order forms.
- Submit a general health question for an informational response, with Gemini support when configured and a local fallback otherwise.

**Emergency safety:** Roomora is not an emergency-response provider or medical service. The ambulance and medicine endpoints currently return simulated responses; they do not dispatch a real ambulance or place a real pharmacy order. In an actual emergency, call **112** directly or contact a qualified healthcare provider. Do not wait for an application response.

### 8. Career counselling

- Complete a structured student profile covering education, skills, interests, goals, and constraints.
- Generate career-pathway recommendations.
- Review skill gaps and a 30/60/90-day learning roadmap.
- Explore suggested learning resources and project ideas.
- Continue with the context-aware AI career-coach chat.

Career API routes require a Firebase ID token in the `Authorization: Bearer <token>` header. Gemini is used for supported AI generation when configured; the backend also contains predefined fallback pathway and roadmap content.

### 9. Administrator and provider operations

- Review platform overview information.
- View and manage property-verification states.
- Review and resolve listing reports.
- View AI-agent activity logs.
- Assign mess ownership and access the mess-provider dashboard.

The current role checks and admin access flow are prototype-level. See [Security and production readiness](#security-and-production-readiness) before deploying this application publicly.

---

## Application architecture

```mermaid
flowchart TD
    U[Student / Administrator / Mess Provider] --> FE[React + TypeScript frontend]
    FE --> AUTH[Firebase Authentication]
    FE --> API[Express API server]
    API --> DATA[Seed data and local JSON persistence]
    API --> AGENT[Concierge task engine and backend tool registry]
    API --> GEMINI[Google Gemini API - optional]
    FE --> N8N[n8n Cloud chatbot workflow]
    API --> N8N
    API --> CAREER[Career profile and roadmap services]
```

### Request flow

1. The React application renders the student, administrator, and provider interfaces.
2. The frontend calls the Express API for listings, visits, bookings, meal services, reports, concierge tasks, and career services.
3. The Express server uses bundled sample data and a local JSON file for selected persisted records.
4. Optional AI features call Gemini through the server-side Google GenAI SDK.
5. The n8n chatbot communicates with the configured n8n Cloud webhook.
6. Student authentication is handled by Firebase Authentication; the career API includes Firebase token middleware.

---

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling and UI | Tailwind CSS 4, custom CSS, Lucide React |
| Animation | Motion |
| Backend | Node.js, Express 4, TypeScript, `tsx` |
| AI | Google GenAI SDK (`@google/genai`) |
| Workflow chatbot | n8n Cloud webhook integration |
| Authentication | Firebase Authentication, Firebase Admin SDK |
| Local persistence | JSON file (`persistent_roomora_db.json`) and in-memory state |
| Build tooling | Vite, TypeScript, Bun lockfile |

---

## Getting started

### Prerequisites

- Node.js version compatible with the installed Vite release (use a current Node.js LTS release).
- npm or Bun.
- A Firebase project for student authentication.
- A Google Gemini API key for Gemini-backed features (optional for the basic application and fallback chat flows).

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd roomora-concierge
```

Replace `<your-repository-url>` with the URL of your GitHub repository.

### 2. Install dependencies

The repository contains a `bun.lock` lockfile. With Bun:

```bash
bun install
```

Or use npm:

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell, you can copy it with:

```powershell
Copy-Item .env.example .env
```

Update `.env`:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

- `GEMINI_API_KEY` enables backend Gemini requests. Keep the real key private and never commit `.env`.
- `APP_URL` is included for hosted/AI Studio deployment configuration. The local application can start without it unless your deployment setup requires it.

### 4. Configure Firebase Authentication

The Firebase web configuration is currently defined in `src/firebaseConfig.ts`.

1. Create or select a Firebase project.
2. Register a Web App in the Firebase project.
3. Replace the configuration object in `src/firebaseConfig.ts` with your own Firebase Web App configuration.
4. In Firebase Console, enable the **Email/Password** sign-in provider.
5. Configure the authorized domains for the environment where the app will run.
6. Test registration, email verification, sign-in, and password reset.

The career API uses Firebase Admin token verification. For a properly secured local or hosted deployment, configure Firebase Admin with Application Default Credentials or a service account supplied securely outside the repository. For example, in PowerShell:

```powershell
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\secure\path\firebase-service-account.json"
```

Do not commit a Firebase service-account JSON file. The current server contains a development fallback that decodes a JWT payload when Firebase Admin verification is unavailable; decoding a token is **not** cryptographic verification. Remove that fallback and require Firebase Admin verification before production use.

### 5. Run the development server

```bash
npm run dev
```

Or, with Bun:

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000).

The `dev` script starts `server.ts`. In development, the Express server mounts Vite in middleware mode, so the frontend and API are served from the same local origin.

---

## Build and production start

Create the optimized frontend build:

```bash
npm run build
```

Start the Express server in production mode after the build has completed:

**macOS / Linux**

```bash
NODE_ENV=production npm start
```

**Windows PowerShell**

```powershell
$env:NODE_ENV="production"
npm start
```

In production mode, `server.ts` serves the generated files from `dist/` and listens on port `3000`. Configure your hosting platform, reverse proxy, and firewall to route traffic to the application server as appropriate.

Available scripts:

| Command | Description |
|---|---|
| `npm run dev` | Start Express with Vite development middleware |
| `npm run build` | Build the frontend into `dist/` |
| `npm start` | Start the server; use `NODE_ENV=production` after building for production serving |
| `npm run preview` | Run Vite's standalone preview server |
| `npm run lint` | Run TypeScript type-checking with `tsc --noEmit` |
| `npm run clean` | Remove generated build output and `server.js` |

---

## Environment and integrations

| Integration | Configuration | Purpose | Current status |
|---|---|---|---|
| Firebase Web SDK | `src/firebaseConfig.ts` | Student email/password authentication | Implemented; supply your own Firebase project configuration |
| Firebase Admin SDK | Application Default Credentials / secure service account | Verify Firebase ID tokens for career routes | Must be configured and enforced for deployment |
| Gemini | `GEMINI_API_KEY` in `.env` | AI chat, health-information fallback path, career generation, and goal parsing | Optional; local fallback content exists for selected flows |
| n8n Cloud | Webhook URL and request header are currently configured in source | Concierge workflow chatbot | Requires the configured n8n workflow to be available |
| Google Maps | Per-record map URLs in data | External navigation to listings and dining locations | Link-based integration |

For a public repository, review the n8n configuration in `src/components/N8nChatbot.tsx` and `server.ts`. Move any private webhook credentials or access tokens into server-only environment variables, avoid exposing them in browser code, and rotate credentials that have already been published if they are sensitive. Do not paste secrets into README files, issues, screenshots, or commits.

---

## API overview

The Express API is implemented in `server.ts`. The following table groups the main routes by feature.

| Module | Method and endpoint | Purpose |
|---|---|---|
| Health | `GET /api/health` | Server status and integration metadata |
| Properties | `GET /api/properties` | Search and filter accommodation listings |
| Properties | `GET /api/properties/:id` | Retrieve a property |
| Properties | `POST /api/properties/:id/recheck-availability` | Recheck the prototype availability state |
| Properties | `POST /api/properties/:id/report` | Submit a listing report |
| Fooding | `GET /api/fooding` or `GET /api/restaurants` | Retrieve dining directory entries |
| Mess | `GET /api/mess-services` | Search mess and tiffin providers |
| Mess | `POST /api/mess-services/:id/order` | Create a meal-order record |
| Visits | `GET /api/visits`, `POST /api/visits` | List and create visit requests |
| Bookings | `GET /api/bookings`, `POST /api/bookings` | List and draft accommodation bookings |
| Bookings | `POST /api/bookings/:id/pay` | Run the **simulated** payment flow |
| Vacancy Watch | `GET /api/vacancy-watches`, `POST /api/vacancy-watches` | List and create watch preferences |
| Vacancy Watch | `PATCH /api/vacancy-watches/:id/toggle`, `DELETE /api/vacancy-watches/:id` | Pause, resume, or delete a watch |
| Roomora chat | `POST /api/chat/roomora` | Gemini-backed or fallback Roomora assistant |
| n8n | `GET /api/n8n/health`, `POST /api/n8n/chat` | Check and proxy the n8n Cloud chatbot |
| Agent | `POST /api/agent/run-session` | Parse a goal and execute its task plan |
| Agent | `GET /api/agent/sessions/:id` | Retrieve an agent session |
| Agent | `POST /api/agent/sessions/:id/approve` | Approve or reject a gated task in the prototype |
| Emergency | `GET /api/emergency/pharmacies` | Retrieve pharmacy data |
| Emergency | `POST /api/emergency/ambulance-request` | Submit a simulated ambulance request |
| Emergency | `POST /api/emergency/medicine-order` | Submit a simulated medicine order |
| Emergency | `POST /api/emergency/health-query` | Request general informational health guidance |
| Career | `GET /api/career/get` | Retrieve the authenticated student's career data |
| Career | `POST /api/career/save-profile` | Save a career profile draft |
| Career | `POST /api/career/analyze` | Generate a career plan |
| Career | `POST /api/career/chat` | Send a message to the career coach |

The career endpoints expect a Firebase ID token in the request header:

```http
Authorization: Bearer <firebase_id_token>
```

The route list is an implementation overview, not a claim that every endpoint is production-secured. See the security notes below.

---

## Project structure

```text
roomora-concierge/
├── app/
│   └── applet/                  # Supporting career applet source
├── src/
│   ├── components/              # Shared UI and modal components
│   │   └── career/              # Career profile, roadmap, and coach components
│   ├── data/                    # Seed accommodation, mess, and dining data
│   ├── services/                # Frontend service modules
│   ├── types/                   # Shared TypeScript types
│   ├── utils/                   # Utility functions
│   ├── views/                   # Application pages and role dashboards
│   ├── App.tsx                  # Main application shell and navigation
│   ├── firebaseConfig.ts        # Firebase Web SDK configuration
│   ├── index.css                # Global styles
│   └── main.tsx                 # React entry point
├── .env.example                 # Environment variable template
├── add_restaurants.py           # Dining-data helper script
├── index.html                   # HTML entry point and page metadata
├── package.json                 # Dependencies and scripts
├── persistent_roomora_db.json   # Local JSON persistence / seed state
├── scraped_fooding.json         # Dining data source file
├── server.ts                    # Express API and server startup
├── tsconfig.json                # TypeScript configuration
└── vite.config.ts               # Vite and Tailwind configuration
```

---

## Data and prototype boundaries

Roomora currently uses a mixture of bundled sample data, local persistence, and in-memory state:

- Accommodation, mess, pharmacy, and dining data are seeded from files under `src/data/` and related JSON data files.
- Many accommodation and mess records are explicitly marked as demo/sample entries in the source data. Listing verification labels and rent assessments should be treated as prototype data, not as independent real-world verification.
- The backend reads and writes selected data to `persistent_roomora_db.json` in the project root. Keep a backup before deleting or replacing this file during local testing.
- Some runtime state, including parts of the visit, booking, vacancy-watch, and agent-session workflows, is held in memory and is not a production database.
- The current server uses a fixed port (`3000`). Adjust the server configuration and deployment setup if your hosting provider requires a different port.

## Security and production readiness

This repository is suitable for development, demonstrations, and continued prototyping. It should **not** be deployed as a production accommodation, payment, healthcare, or emergency-response service without further engineering.

| Area | Current implementation | Required before production |
|---|---|---|
| Admin authentication | The admin login comparison is implemented in frontend code | Replace with server-side authentication and role-based authorization; do not rely on client-side checks |
| API authorization | Most operational API routes do not enforce an authenticated user or role | Add server-side authentication, authorization, ownership checks, validation, and rate limiting to protected routes |
| Firebase token verification | Career routes use Firebase token middleware; a development JWT-decoding fallback exists | Configure Firebase Admin verification and remove the unverified fallback |
| Mess administrator access | Prototype ownership checks use assigned email values | Verify Firebase identity and provider role on the server for every protected operation |
| Booking and payment | Payment status and transaction reference are generated by the demo backend | Integrate a real payment provider, server-side webhook verification, refunds, receipts, and secure escrow logic |
| Emergency and medicine requests | API responses are simulated | Integrate verified emergency-service and pharmacy partners; do not represent demo responses as dispatch confirmations |
| SMS / WhatsApp | Some responses describe notifications, but no messaging provider is configured here | Integrate a provider and track delivery results accurately |
| Vacancy notifications | Watch preferences are stored; no scheduled matching/notification worker is included | Add a scheduler or queue, matching logic, and an email/push notification provider |
| Data storage | Local JSON plus in-memory state | Use a managed database, migrations, access controls, backups, and concurrency-safe writes |
| Listing verification | Verification and fair-rent values are part of the application data model | Establish real identity, property-inspection, and rent-benchmarking processes |

Additional safeguards for deployment:

- Keep Gemini keys, service-account files, webhook credentials, and other secrets on the server only.
- Add request validation, output filtering, audit retention, and abuse protection to public endpoints.
- Review privacy, consent, retention, and deletion requirements before collecting student identity, contact, or career-profile information.
- Ensure health guidance is clinically reviewed and clearly presented as informational rather than diagnosis or treatment.
- Do not use seeded sample phone numbers, availability, ratings, prices, or provider records as live operational information.

---

## Development notes

- `server.ts` starts the Express server and mounts Vite middleware when `NODE_ENV` is not `production`.
- In production mode, the server expects a prior Vite build in `dist/` and serves it as static content.
- The local JSON persistence file is written by the backend. Avoid editing it while the server is running unless you understand how the in-memory state is synchronized.
- The `PathPilot AI` navigation item currently points to a separate externally hosted application; it is not served from this repository.

## Contributing

Contributions are welcome. A practical workflow is:

1. Fork the repository and create a feature branch.
2. Keep UI components, page views, API logic, shared types, and data definitions in their respective folders.
3. Do not commit `.env`, Firebase service-account files, private webhook credentials, or real student data.
4. Run the type-check and production build before opening a pull request:

   ```bash
   npm run lint
   npm run build
   ```

5. Describe the change, the test steps, and any new environment variables or external services in the pull request.

Use clear commit messages, for example:

```text
feat: add accommodation comparison filters
fix: validate vacancy watch input
docs: clarify local setup and demo integrations
```

## License

No repository-level `LICENSE` file was included in the supplied project archive. Add an appropriate license file before describing the project as open source or accepting contributions under specific reuse terms.

---

<div align="center">
  <strong>Roomora Concierge</strong><br />
  <sub>Making student living easier to discover, plan, and manage.</sub>
</div>
