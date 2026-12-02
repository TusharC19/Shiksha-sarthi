# Shiksha Sarthi

Shiksha Sarthi is a web-based learning and assessment platform built to help students prepare for the **National Means-cum-Merit Scholarship (NMMS) examination**. Students can practise questions, take quizzes, and review their performance. Teachers can manage questions, create quizzes, and view assessment analytics.

The platform was developed as a team project during an internship associated with the **Indian Institute of Technology Bhilai** and was deployed for use at a school.

## Features

### For students

- Browse practice questions by subject and topic.
- Attempt individual and group quizzes.
- Review quiz results and student performance reports.
- Access Hindi question hints, including hints generated with Google Gemini when one is not already provided.

### For teachers

- Add questions to the question bank.
- Create and manage quizzes.
- Review quiz details and student performance analytics.

### Deployment context

- Designed for school use and deployed in a real-school setting.
- An offline, LAN-based deployment approach was documented for schools with limited internet connectivity.

## Architecture

The application uses a client–server architecture with a React web client, an Express API, and MongoDB persistence.

```mermaid
flowchart LR
    Student[Student] --> Web[React web application]
    Teacher[Teacher] --> Web
    Web -->|HTTP / JSON| API[Node.js and Express API]
    API -->|Mongoose| DB[(MongoDB)]
    API -.->|Generate Hindi hints| Gemini[Google Gemini API]
```

1. **Web client:** React and TypeScript provide the student and teacher interfaces, including practice, quizzes, reporting, and analytics.
2. **API:** Node.js and Express expose endpoints for questions, quizzes, students, teachers, reports, and schools.
3. **Database:** MongoDB stores application data. Mongoose defines and accesses the data models.
4. **Hint generation:** The API can request a Hindi hint from Google Gemini when a question does not already have one.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI and styling | Tailwind CSS, shadcn/ui, Radix UI, Lucide |
| Client-side data and routing | Axios, TanStack Query, React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Visualization | Recharts, Chart.js |
| AI integration | Google Gemini API |

## Project structure

```text
.
├── src/
│   ├── components/       # Shared interface and question components
│   ├── contexts/         # Authentication and quiz state
│   └── pages/
│       ├── student/      # Student practice, quiz, and report pages
│       └── teacher/      # Teacher quiz management and analytics pages
├── backend/
│   ├── models/           # Mongoose data models
│   ├── routes/           # Express API route handlers
│   └── index.js          # API server and database connection
├── public/               # Static frontend assets
└── README.md
```

## Configuration

The backend reads its configuration from environment variables. Create a `backend/.env` file and provide:

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `GEMINI_API_KEY` | Google Gemini API key used for hint generation |
| `PORT` | Optional API port; defaults to `5000` |

Keep `.env` files and API keys private. Do not commit credentials to source control.

## Demo access

The repository includes these demonstration credentials:

| Account | ID | Password |
|---|---:|---:|
| Student demo | `1256` | `1256` |
| Teacher demo | `1256` | `1256` |

These are demo-only credentials and should not be used for production accounts.

## Certificate

[View the internship certificate](https://drive.google.com/file/d/1ueMQGvFmJESv_mr63fdgRRi_Vrhtzakr/view?usp=drive_link)
