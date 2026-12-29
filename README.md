# Share Plate

**Tagline:** _Share More, Waste Less._

**Share Plate** is an AI-assisted food donation and coordination platform that connects food donors (such as restaurants, hostels and event organizers) with NGOs and volunteers. It helps coordinate surplus-food listings, donation requests and pickups through one web application.

> **Project status:** College team project / MVP in development  
> **Planned team size:** 5 members

---

## 1. Project Objectives

- Make it easier for donors to share details of available surplus food.
- Help NGOs discover and request suitable food donations.
- Coordinate volunteers for pickup and delivery.
- Use AI to assist with food descriptions, FAQs and NGO recommendations.
- Provide an admin area for organization verification and platform monitoring.

**Food-safety note:** Share Plate is a coordination platform, not a food-safety certification system. AI must never declare food safe to consume. Food handling and acceptance decisions remain with responsible people and must follow applicable food-safety requirements.

---

## 2. Main User Roles

| Role      | Main responsibilities                                                                 |
| --------- | ------------------------------------------------------------------------------------- |
| Donor     | Register, create food listings, review NGO requests and approve or reject requests.   |
| NGO       | Maintain organization details, browse available listings and request donations.       |
| Volunteer | View assigned pickups and update pickup/delivery progress.                            |
| Admin     | Review organization verification requests and monitor listings and platform activity. |

---

## 3. Technology Stack

| Layer           | Planned technology                             | Purpose                                                    |
| --------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| Frontend        | Next.js, TypeScript                            | Website pages and user dashboards                          |
| Styling         | Tailwind CSS                                   | Responsive UI and styling                                  |
| Backend         | Python, FastAPI, Pydantic                      | REST APIs, business logic and validation                   |
| Database        | PostgreSQL (Supabase)                          | Store users, organizations, listings, requests and pickups |
| Authentication  | Supabase Auth                                  | User sign-up and sign-in                                   |
| File storage    | Supabase Storage                               | Food listing photos                                        |
| AI              | Gemini API                                     | Listing-description assistance and FAQ responses           |
| Charts          | Recharts                                       | Admin statistics and impact charts                         |
| Maps            | OpenStreetMap and a suitable geocoding service | Display and compare locations                              |
| Version control | Git and GitHub                                 | Team collaboration and source control                      |
| Deployment      | Vercel (frontend), Google Cloud Run (backend)  | Hosting the application                                    |

Technology choices may be adjusted by the team if integration or service limits require it. Google Cloud Run provides a usage-based free allowance for eligible usage; it is not an unlimited-free guarantee, so check current pricing and configure budget alerts before deployment.

---

## 4. Team Responsibilities

The five members are organized into **two combined development teams**. Madhu and Khushboo will jointly handle the frontend, database, authentication and NGO-facing experience. Utsaw, Ankit and Bitu will jointly handle the backend, donation workflow, AI features, volunteer workflow, admin tools and analytics.

| Team                                                                      | Members                                       | Combined responsibilities                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Team 1 — Frontend, Database, Authentication & NGO Module**              | **Madhu Kumari** and **Khushboo Kumari**      | Build the Next.js interface and responsive pages; create login/register screens and role-based user experience; design the PostgreSQL/Supabase database; configure Supabase Auth and user roles; build donor and NGO dashboards; implement NGO registration/profile and listing-browsing screens; support NGO verification screens; connect frontend pages to backend APIs.                                                               |
| **Team 2 — Backend, Donation Workflow, AI, Volunteer, Admin & Analytics** | **Utsaw**, **Ankit Kumar** and **Bitu Kumar** | Build the FastAPI backend and validation; implement food-listing and donation-request APIs; manage donor approval/rejection and pickup/delivery status; integrate Gemini-powered listing-description and FAQ assistance; implement NGO recommendation and matching logic; build volunteer pickup assignment and status workflow; build admin verification and monitoring features; create donation statistics, charts and impact reports. |

### Suggested internal coordination

**Team 1 — Madhu Kumari and Khushboo Kumari**

- Madhu can lead page layouts, reusable UI components, responsive design and frontend/API integration.
- Khushboo can lead database schema, Supabase Auth, role handling and NGO data workflows.
- Both members should coordinate on donor/NGO dashboards, forms, navigation and frontend testing.

**Team 2 — Utsaw, Ankit Kumar and Bitu Kumar**

- Utsaw can lead FastAPI architecture, core APIs, validation, permissions and donation workflow.
- Ankit can lead Gemini integration, AI-assisted descriptions, FAQ support and NGO matching logic.
- Bitu can lead volunteer pickup workflow, admin dashboard, verification interface and analytics.
- All three should coordinate on shared backend schemas, API contracts and end-to-end integration.

### Shared responsibilities

The following work will be completed by **all five members**:

- Agree on the database schema, API contract and status workflow before integration.
- Review and test the complete application together.
- Fix integration bugs and check role-based access.
- Contribute to GitHub reviews and merge decisions.
- Configure and verify the frontend and backend deployments.
- Prepare the final project report, presentation and demonstration.
- Help another member when a module is blocked.

Each member should document their contribution and test their part before integration. The two teams should integrate their work regularly rather than waiting until the final days.

---

## 5. Core Features

### Donor

- Create, edit and manage food listings.
- Add food category, quantity, preparation time, pickup deadline and location.
- Review incoming donation requests.
- Approve or reject requests.

### NGO

- Register an organization and submit details for verification.
- Browse available food listings.
- Request a donation.
- Track request and delivery status.

### Volunteer

- View pickup assignments.
- View pickup and delivery information.
- Update progress, such as picked up or delivered.

### Admin

- Review NGO verification submissions.
- Monitor users, listings and donation activity.
- View platform statistics and reported impact.

### AI-assisted features

- Suggest clearer descriptions for food listings.
- Answer platform FAQs using approved project information.
- Explain NGO recommendations based on eligibility and matching factors.
- Flag possible duplicate listings for human review.

AI output is advisory. Important actions and food-related decisions must remain subject to human review.

---

## 6. High-Level Application Flow

1. A donor signs in and creates a food listing.
2. The backend validates and stores the listing.
3. Eligible NGOs can view the listing and submit a donation request.
4. The donor reviews the request and accepts or rejects it.
5. A volunteer can be assigned to an accepted donation.
6. The volunteer updates pickup and delivery progress.
7. The platform records the completed workflow and updates dashboard statistics.

---

## 7. Suggested Repository Structure

```text
Share-Plate/
├── web/                         # Next.js frontend
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── donor/
│   │   ├── ngo/
│   │   ├── volunteer/
│   │   ├── admin/
│   │   └── donations/
│   ├── components/
│   ├── lib/
│   ├── types/
│   └── package.json
│
├── api/                         # FastAPI backend
│   ├── app/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── db/
│   │   └── main.py
│   ├── tests/
│   └── requirements.txt
│
├── database/
│   └── schema.sql
│
├── docs/
│   ├── architecture.md
│   ├── api-endpoints.md
│   └── database-design.md
│
├── .gitignore
└── README.md
```

This is the proposed structure. Create folders and files as the implementation requires; avoid committing empty placeholder files unless needed.

---

## 8. Suggested Database Tables

| Table               | Example data                                                            |
| ------------------- | ----------------------------------------------------------------------- |
| `profiles`          | Auth user ID, name, role and creation date                              |
| `organizations`     | Owner, organization name/type, address and verification status          |
| `food_listings`     | Donor, title, category, quantity, preparation time, deadline and status |
| `donation_requests` | Listing, NGO, request message and decision status                       |
| `pickups`           | Donation request, volunteer and pickup/delivery status                  |
| `notifications`     | Recipient, message and read status                                      |

Use foreign keys and appropriate constraints. Enforce authorization in backend/database policies, not only by hiding frontend controls.

---

## 9. Suggested API Endpoints

| Method  | Endpoint                   | Purpose                                  |
| ------- | -------------------------- | ---------------------------------------- |
| `GET`   | `/health`                  | Backend health check                     |
| `GET`   | `/listings`                | Browse food listings                     |
| `POST`  | `/listings`                | Create a food listing                    |
| `GET`   | `/listings/{id}`           | Get listing details                      |
| `PATCH` | `/listings/{id}`           | Update a listing                         |
| `POST`  | `/listings/{id}/requests`  | Submit a donation request                |
| `PATCH` | `/requests/{id}/decision`  | Donor accepts or rejects a request       |
| `POST`  | `/requests/{id}/pickup`    | Create a pickup assignment               |
| `PATCH` | `/pickups/{id}/status`     | Update pickup/delivery status            |
| `POST`  | `/ai/describe-listing`     | Generate a suggested listing description |
| `GET`   | `/ai/matches/{listing_id}` | Get eligible NGO recommendations         |
| `GET`   | `/admin/summary`           | Get admin statistics                     |

The final API contract, request fields and response formats should be agreed upon by the frontend, backend and database members before integration.

---

## 11. Git and Collaboration Rules

1. Keep `main` stable; do not directly push unfinished work to it.
2. Create a feature branch for each task, for example:
   - `feature/donor-frontend`
   - `feature/ngo-module`
   - `feature/listing-api`
   - `feature/ai-matching`
   - `feature/volunteer-admin`
3. Make small, descriptive commits.
4. Open a pull request and ask another member to review it.
5. Do not overwrite another member's files without coordination.
6. Share API and schema changes with the team before merging.
7. Integrate frequently rather than waiting until the final days.

---

## 12. Environment Variables

Create local `.env` files and keep them out of Git.

### Frontend (`web/.env.local`)

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_API_BASE_URL=
```

### Backend (`api/.env`)

```env
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
GEMINI_API_KEY=
DATABASE_URL=
CORS_ORIGINS=
```

**Security requirements:**

- Never commit real API keys, passwords, service-role keys or database credentials.
- Never use a `NEXT_PUBLIC_` prefix for secret keys.
- Keep privileged Supabase keys and the Gemini API key on the backend only.
- Configure production secrets through Vercel and Google Cloud Run environment settings.

---

## 13. Testing Checklist

- [ ] Users can register and sign in.
- [ ] Each role can access only its permitted features.
- [ ] Donors can create and manage listings.
- [ ] NGOs can browse listings and submit requests.
- [ ] Donors can accept or reject requests.
- [ ] Volunteers can update assigned pickup statuses.
- [ ] Admin can review NGO verification submissions.
- [ ] AI features return useful responses and handle errors.
- [ ] Invalid or expired listings cannot be requested.
- [ ] Duplicate requests and conflicting status updates are handled.
- [ ] Frontend works on mobile and desktop.
- [ ] Deployed frontend can communicate with the deployed backend.

---

## 14. Future Enhancements

- SMS or WhatsApp notifications, subject to provider availability and consent.
- Live volunteer location sharing with clear user consent.
- More advanced demand forecasting based on reliable historical data.
- Multi-language interface.
- More detailed NGO capacity and scheduling tools.

These are optional future improvements.

---

## 15. Project Outcome

The expected MVP is a working web platform where donors can list surplus food, NGOs can request donations, volunteers can coordinate pickups, and administrators can verify organizations and monitor activity. AI will support descriptions, FAQs and recommendations while people retain responsibility for operational and food-safety decisions.

**Share Plate — Reducing food waste through smarter donation coordination.**
