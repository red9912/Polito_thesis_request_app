# PoliTo Thesis Request App

![Coverage](https://img.shields.io/badge/Coverage-54.92%25-yellow)
![Total tests](https://img.shields.io/badge/Total%20tests-109-green)

PoliTo Thesis Request App is a full-stack web application developed for the Software Engineering 2 course at Politecnico di Torino. Its purpose is to support the thesis proposal workflow between teachers and students: teachers publish and manage thesis proposals, while students browse available topics, inspect the proposal details, and submit applications.

The application models the main academic entities involved in this workflow, including students, teachers, degree programs, thesis proposals, student careers, and thesis applications.

## Main Features

- SAML-based login through Auth0, with user role resolution from the local database.
- Student and teacher roles with different navigation paths and permissions.
- Thesis proposal browsing with filters by title, supervisor, co-supervisor, keywords, research group, degree program, level, type, and expiration date.
- Proposal creation and update for teachers.
- Proposal deletion when no accepted application exists and the proposal is not expired.
- Student application submission for a selected proposal.
- Teacher application management, including viewing applicants, checking student details and career data, accepting an application, and refusing applications.
- Automatic refusal of pending applications for the same proposal when one application is accepted.
- Email notification support for application acceptance or refusal.

## Technology Stack

### Frontend

- React 18
- Vite
- React Router
- React Bootstrap and Bootstrap
- Tailwind CSS
- Axios and Fetch API
- Day.js
- React Hook Form

### Backend

- Node.js
- Express
- Passport with `passport-saml`
- Prisma ORM
- PostgreSQL
- Express Session
- Helmet, CORS, Cookie Parser, Body Parser
- Nodemailer

### Testing

- Jest
- Supertest
- React Testing Library
- Cypress test folders are present for end-to-end and component-oriented tests

## Project Structure

```text
.
+-- client/                         # React/Vite frontend
|   +-- src/
|   |   +-- api/                    # Axios-based API helpers
|   |   +-- components/             # Shared UI components
|   |   +-- pages/                  # Route-level pages
|   |   +-- API.js                  # Fetch-based API helpers
|   |   +-- App.jsx                 # Client routing and role-based views
|   +-- package.json
+-- server/                         # Express backend
|   +-- src/
|   |   +-- constants/              # Application constants
|   |   +-- controllers/            # Business logic and Prisma access
|   |   +-- routes/                 # REST API route definitions
|   |   +-- services/               # Database service setup
|   |   |   +-- docker-compose.yml  # PostgreSQL service
|   |   |   +-- prisma/             # Prisma schema, migrations, seed script
|   |   +-- app.js                  # Express app configuration
|   |   +-- server.js               # Server entry point
|   +-- package.json
+-- package.json                    # Root-level test dependencies/scripts
+-- jest.config.js
+-- retrospective.md
```

## Application Roles

### Student

A student can:

- log in through the SAML flow;
- browse and filter thesis proposals;
- open proposal details;
- apply to a proposal;
- view student-related detail pages.

### Teacher

A teacher can:

- log in through the SAML flow;
- create new thesis proposals;
- update existing proposals;
- delete proposals when allowed by the business rules;
- browse received applications;
- inspect student details and career records;
- accept or refuse applications;
- trigger email notifications for application decisions.

## Data Model

The database schema is defined in `server/src/services/prisma/schema.prisma`.

Main models:

- `Teacher`: thesis supervisors, identified by an external authentication id.
- `Student`: students, degree information, applications, and career records.
- `Degree`: degree programs connected to students and proposals.
- `Proposal`: thesis proposals with supervisor, co-supervisors, keywords, groups, type, level, expiration date, and required knowledge.
- `Application`: student applications for proposals, with status and optional comments.
- `Career`: student exam records.
- `Courses`: course metadata.

The backend uses Prisma to query and update these entities.

## Backend API Overview

The Express server listens on port `3001` by default.

Main route groups:

- `GET /proposals`: list proposals.
- `POST /proposals`: create a proposal.
- `POST /proposals/update`: update a proposal.
- `DELETE /proposals/:id`: delete a proposal when allowed.
- `GET /proposals/title/:searchString`: search proposals by title.
- `GET /proposals/supervisor/:surname`: search proposals by supervisor surname.
- `GET /proposals/cosupervisor/:surname`: search proposals by co-supervisor.
- `GET /proposals/keywords/:keywords`: search proposals by comma-separated keywords.
- `GET /proposals/groups/:groups`: search proposals by groups.
- `GET /proposals/type/:type`: filter proposals by type.
- `GET /proposals/level/:level`: filter proposals by level.
- `GET /proposals/cds/:cds`: filter proposals by degree code.
- `GET /proposals/expiration/:date`: filter proposals by expiration date.
- `POST /proposals/filter`: apply multiple proposal filters.
- `GET /teachers`: list teachers.
- `GET /degrees`: list degree programs.
- `POST /applications`: create an application.
- `GET /applications/:teacherId`: list applications for proposals supervised by a teacher.
- `GET /applications/proposal/:proposalId`: get proposal details for an application view.
- `GET /applications/student/:studentId`: get student, degree, application, and career data.
- `POST /applications/accept-application/:applicationId`: accept an application.
- `POST /applications/refuse-application/:applicationId`: refuse an application.
- `POST /applications/reject-waiting-applications/:proposalId`: refuse pending applications for a proposal.
- `GET /sessions/current`: return the currently authenticated user.
- `GET /login`: start the SAML login flow.
- `POST /login`: SAML callback endpoint.
- `GET /logout`: terminate the current session.
- `POST /notifications/send-email`: send an application decision email.

## Local Setup

### Prerequisites

- Node.js
- npm
- Docker and Docker Compose
- PostgreSQL can be run through the provided Docker Compose file

### 1. Install Dependencies

Install root-level dependencies:

```bash
npm install
```

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

Install service-level dependencies used by the database scripts:

```bash
cd src/services
npm install
```

### 2. Configure Environment Variables

Create an environment file for the database service in:

```text
server/src/services/.env
```

Required database variables:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=thesis_app
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/thesis_app"
```

The backend also reads email credentials for Nodemailer:

```env
EMAIL_USER=your-mailgun-user
EMAIL_PASSWORD=your-mailgun-password
```

The current notification controller uses Mailgun SMTP (`smtp.mailgun.org`) and sends test notifications to a hard-coded recipient address. Update `server/src/controllers/notifications.js` if production recipient handling is required.

### 3. Start the Database

From `server/src/services`:

```bash
npm run docker:init
npm run db:push
npm run db:generate
```

Useful Prisma commands from the same folder:

```bash
npm run db:studio
npm run db:migrate
npm run db:reset
npm run db:deploy
```

### 4. Start the Backend

From `server`:

```bash
npm run dev
```

The backend runs at:

```text
http://localhost:3001
```

### 5. Start the Frontend

From `client`:

```bash
npm run dev
```

The frontend is expected to run at one of the allowed development origins:

```text
http://localhost:5173
http://localhost:5174
http://127.0.0.1:5173
```

These origins are configured in `server/src/app.js` for CORS with credentials.

## Authentication Notes

Authentication is implemented with Passport SAML and Auth0. After a successful SAML login, the backend checks whether the Auth0 user id exists in the `Teacher` or `Student` table and returns a normalized user object:

```js
{
  id: "...",
  name: "...",
  role: "student" | "teacher",
  email: "..."
}
```

For local testing, the database must contain users matching the Auth0 identifiers used by the SAML tenant.

Example users documented in the original project setup:

| User ID | Email | Role |
| --- | --- | --- |
| `auth0|655fd050022f6b2083b391fe` | `s123456@studenti.polito.it` | student |
| `auth0|6562618e022f6b2083b51755` | `s654321@studenti.polito.it` | student |
| `auth0|655fd0b96d87729b6b3e0795` | `s123456@polito.it` | teacher |
| `auth0|656262016d87729b6b3f8a7c` | `s654321@polito.it` | teacher |

If these records are missing, login can succeed at the identity-provider level but fail inside the application because the local role lookup cannot resolve the user.

## Proposal Deletion Rule

The backend allows proposal deletion only when:

- the proposal exists;
- the proposal has no accepted applications;
- the proposal is not expired.

When a proposal is deleted, related applications are set to the canceled status before the proposal is removed.

## Application Decision Rule

When a teacher accepts one application:

- the selected application status is set to accepted;
- the frontend then requests the proposal id for that application;
- pending applications for the same proposal are refused.

Teachers can also refuse individual applications.

## Tests

Run root-level Jest tests:

```bash
npm test
```

Run root-level coverage:

```bash
npm run coverage
```

Run backend unit tests from `server`:

```bash
npm run test:unit
```

The repository also contains Cypress folders under `server/src/tests` and `server/src/tests-cypress`.

## Known Implementation Notes

- The frontend currently uses both `fetch` helpers in `client/src/API.js` and Axios helpers in `client/src/api/api.js`.
- The backend is fixed to port `3001`.
- The frontend API base URL is fixed to `http://localhost:3001/`.
- The SAML callback redirects to `http://localhost:5173/idp/profile/SAML2/Redirect`.
- Some setup steps still require manually inserting or synchronizing Auth0-backed users in the local database.
- The notification recipient is currently hard-coded in the backend notification controller.
