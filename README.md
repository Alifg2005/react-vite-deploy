# Educational Platform (front end)

The front end of an educational platform for courses, camps, competitions and projects, with separate dashboards for students, trainers and admins.

## Features

- Public catalogue of courses, camps and competitions
- Student area with programs, payment and profile pages
- Trainer dashboard: schedule, programs, notifications, support and program analytics
- Admin dashboard: programs, users, team, news and events, approval requests, complaints, reports and schedule
- Role-based layouts and routing
- Shared state through React Context, with mock data in one place (`src/mock.ts`)
- Charts with Recharts

## Tech stack

React 19 · TypeScript · Vite · Tailwind CSS v4 · React Router · Recharts · ESLint

## Run locally

```bash
cd my-react-app
npm install
npm run dev
```

## Project structure

```
my-react-app/src
├── app/          # App and routes
├── layouts/      # Auth, main and student layouts
├── features/     # admin, trainer, payment, profile ...
├── context/      # React Context providers
├── shared/       # Shared components
└── mock.ts       # Sample data
```
