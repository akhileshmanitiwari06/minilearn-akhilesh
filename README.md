# MiniLearn

MiniLearn is a lightweight Udemy-style learning platform built as part of the iLipi Learning technical assignment.


---

## Demo

Frontend: http://localhost:3000

Backend API: http://localhost:5000

Demo Video: https://www.loom.com/share/de04a26eb02a4707854a4a417331e9fe


## Features

### Learner
- Browse courses
- View lessons
- Mark lessons complete
- Track progress
- Attempt quizzes

### Instructor
- Create courses
- Create sections
- Create lessons
- Generate quizzes using AI

### AI Features
- Gemini 2.5 Flash integration
- Strict JSON response validation
- Retry mechanism
- 30-second timeout
- Quiz persistence
- Validation of malformed responses


## Assignment Notes

- SQLite was used for faster local setup and simpler evaluation.
- Authentication is intentionally mocked using a demo user as requested in the assignment.
- Focus was placed on API design, database modeling, AI integration, validation, testing, and end-to-end learner workflows.

---

# Tech Stack

Backend
- Node.js 20
- Express
- SQLite
- Knex
- Express Validator

Frontend
- React
- TypeScript
- TailwindCSS

AI
- Google Gemini 2.5 Flash

---

# Setup

## Backend

cd backend

npm install

npm run migrate

npm run seed

npm run dev

Backend runs on:
http://localhost:5000

## Frontend

cd frontend

npm install

npm run dev

Frontend runs on:
http://localhost:3000

---

# Environment Variables

PORT=5000
NODE_ENV=development
DATABASE_URL=./db.sqlite
JWT_SECRET=your_secret
GEMINI_API_KEY=your_api_key
GOOGLE_CLIENT_ID=your_google_client_id

---

# Database

Tables:

- users
- courses
- sections
- lessons
- enrollments
- lesson_progress
- quiz_questions
- quiz_attempts

---


# API Endpoints

GET /api/courses

GET /api/courses/:id

POST /api/courses

POST /api/courses/:id/enroll

GET /api/courses/:id/progress

GET /api/courses/:id/quiz

POST /api/courses/:id/quiz/generate-from-lessons

POST /api/courses/:id/quiz/attempt

## Example Response (GET /api/courses)

```json
[
  {
    "id": "course-id",
    "title": "Introduction to JavaScript",
    "description": "Learn JavaScript fundamentals",
    "sectionsCount": 2,
    "lessonsCount": 6
  }
]

```

### Sample CURL Commands

### Get All Courses

```bash
curl http://localhost:5000/api/courses
```

### Get Single Course

```bash
curl http://localhost:5000/api/courses/<course-id>
```

### Create Course

```bash
curl -X POST http://localhost:5000/api/courses \
-H "Content-Type: application/json" \
-d '{
  "title":"Node.js Fundamentals",
  "description":"Learn Node.js from scratch"
}'
```

### Enroll In Course

```bash
curl -X POST http://localhost:5000/api/courses/<course-id>/enroll \
-H "x-user-id: <user-id>"
```

### Get Progress

```bash
curl http://localhost:5000/api/courses/<course-id>/progress?userId=<user-id>
```

### Get Quiz

```bash
curl http://localhost:5000/api/courses/<course-id>/quiz
```

### Generate AI Quiz

```bash
curl -X POST http://localhost:5000/api/courses/<course-id>/quiz/generate-from-lessons \
-H "Content-Type: application/json" \
-d '{
  "count":5
}'


```
## AI Generate Example Response

Example Response


```json
[
  {
    "id": "question-id",
    "question_text": "Which keyword is used to declare a constant variable?",
    "options": ["var", "let", "const", "define"]
  }
]


```
### Attempt Quiz

```bash
curl -X POST http://localhost:5000/api/courses/<course-id>/quiz/attempt \
-H "Content-Type: application/json" \
-d '{
  "quizQuestionId":"question-id",
  "selectedOptionIdx":1,
  "userId":"demo-user"
}'
```



---


### LLM Provider

I selected Gemini 2.5 Flash because:

- Fast inference speed
- Good structured JSON generation
- Low cost
- Generous free tier

API Key:
https://aistudio.google.com/




# Costs & Limits

Current Rate Limit:
10 AI generations per IP per hour

Estimated Cost:
Gemini 2.5 Flash is extremely low cost and typically costs only a fraction of a cent for the lesson sizes used in this project.

Scaling Improvements:
- Redis caching
- Prompt caching
- PostgreSQL migration
- DB indexing on enrollments and lesson progress



# If I Had Real Auth

I would use:

- JWT access tokens
- Refresh tokens
- HttpOnly cookies
- RBAC

Roles:

Learner
Instructor
Admin

Admin would have full platform control.





# What I'd Do With Another Week

- Full RBAC implementation
- Course editing/deletion
- Admin dashboard
- Rich text lessons
- Quiz analytics
- Redis caching
- Docker deployment
- PostgreSQL production migration



# Known Tradeoffs

Due to assignment time constraints:

- SQLite used instead of PostgreSQL
- Quiz attempts stored per-question
- Admin UI not exposed
- Authentication mocked



## Available Scripts

Backend:

npm run dev
# Starts development server

npm start
# Starts production server

npm run migrate
# Runs database migrations

npm run seed
# Seeds database

npm test
# Runs Jest test suite

# Testing

Run tests:

```bash
npm test
```

Current Status:

* Test Suites: 3 passed
* Tests: 20 passed

Coverage Includes:

* API Integration Tests
* Quiz Validation Tests
* Course Service Tests





---


# Project Status

Implemented:
- Course Management APIs
- Enrollment & Progress Tracking
- Quiz Attempt Workflow
- AI Quiz Generation with Gemini
- Validation & Retry Logic
- Rate Limiting
- Jest Integration Tests
- React Frontend

Test Results:
- 3 Test Suites Passed
- 20 Tests Passed

Status:
Assignment Complete
