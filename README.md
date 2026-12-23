# PrepPilot – AI Mock Interviewer

PrepPilot is a full-stack MERN application that turns a resume and a job description into a personalised interview preparation plan. It uses the Gemini API to generate likely interview questions, a resume-to-job match score, skill gaps and a day-by-day roadmap.

## Features

- **Resume upload:** accepts PDF and DOCX files up to 3 MB and extracts their text
- **Match score:** an AI-estimated score from 0 to 100 for how well the profile fits the job
- **Technical and behavioural questions:** each with the interviewer's intention and a guide to answering it
- **Skill gaps:** marked as low, medium or high severity
- **Preparation roadmap:** a day-wise plan with a focus area and tasks
- **Tailored resume:** AI-generated HTML converted to an A4 PDF with Puppeteer
- **Report history:** previous reports, newest first
- **Authentication:** register, login and logout using JWT cookies, bcrypt password hashing and a token blacklist

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Sass |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| AI | Gemini API (`@google/genai`), Zod for the output schema |
| Files | Multer, pdf-parse, Mammoth, Puppeteer |
| Auth | JSON Web Tokens, bcryptjs, cookie-parser |

## How It Works

```mermaid
flowchart LR
    A[Resume + job description] --> B[Auth middleware]
    B --> C[Multer upload]
    C --> D[Extract PDF or DOCX text]
    D --> E[Gemini with JSON schema]
    E --> F[(MongoDB)]
    F --> G[Report in React]
```

1. The user logs in and submits a resume, a job description and an optional self-description.
2. The backend verifies the JWT cookie and checks that the token isn't blacklisted.
3. Multer holds the file in memory while its text is extracted.
4. The text goes to Gemini with a JSON schema generated from Zod.
5. The structured report is saved in MongoDB and shown in the React app.

## Project Structure

```text
PrepPilot/
├── Backend/
│   ├── server.js
│   └── src/
│       ├── config/         # Database connection
│       ├── controllers/    # Request handlers
│       ├── middlewares/    # Auth and file upload
│       ├── models/         # Mongoose schemas
│       ├── routes/         # API routes
│       └── services/       # Gemini and PDF generation
└── Frontend/
    └── src/
        ├── features/
        │   ├── auth/       # Login, register, protected routes
        │   └── interview/  # Home page and report page
        └── app.routes.jsx
```

## Getting Started

### Prerequisites

- Node.js (a current LTS version) and npm
- A MongoDB database, local or Atlas
- A Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/Kanav-B-crypto/PrepPilot.git
cd PrepPilot
```

### 2. Start the backend

```bash
cd Backend
npm install
```

Create a `.env` file inside `Backend`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

Never commit this file. Then run:

```bash
npm run dev
```

The API runs at `http://localhost:3000`.

### 3. Start the frontend

In a second terminal, from the project root:

```bash
cd Frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## API Endpoints

### Auth

| Method | Endpoint | Description | Login required |
|---|---|---|---|
| POST | `/api/auth/register` | Create an account | No |
| POST | `/api/auth/login` | Log in | No |
| GET | `/api/auth/logout` | Clear the cookie and blacklist the token | No |
| GET | `/api/auth/get-me` | Get the current user | Yes |

### Interview

| Method | Endpoint | Description | Login required |
|---|---|---|---|
| POST | `/api/interview/` | Generate a report (`multipart/form-data`) | Yes |
| GET | `/api/interview/` | List the user's reports | Yes |
| GET | `/api/interview/report/:interviewId` | Get one report | Yes |
| GET | `/api/interview/resume/pdf/:interviewReportId` | Generate a tailored resume PDF | Yes |

Fields for generating a report: `resume` (file), `jobDescription` (text) and `selfDescription` (text, optional).

## Design Decisions

- **Embedded documents:** questions, skill gaps and the roadmap are stored inside the report because they are always read together, so one query loads everything.
- **Compound index:** `{ user: 1, createdAt: -1 }` supports the history query by filtering on user and returning the newest reports first.
- **Token blacklist:** a JWT stays valid until it expires, so logged-out tokens are stored and rejected.

## Future Improvements

- Request timeouts and retries for Gemini calls
- A background queue for AI and PDF generation
- Rate limiting and pagination
- A TTL index to remove expired blacklisted tokens
- Automated tests

## Author

**Kanav Bansal** – [GitHub](https://github.com/Kanav-B-crypto)
