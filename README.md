# manomokyk.la

A review platform for Lithuanian schools and teachers. Students and parents can find a school, see how its teachers are rated, and leave their own reviews.

*Lietuviškai: informacinė platforma mokyklų ir mokytojų paieškai, kurioje vartotojai gali dalintis atsiliepimais ir vertinimais.*

## Features

- **Browse schools and teachers**, each with a profile page and an overall rating.
- **Google sign-in** with NextAuth.js. Pages for adding content and the user dashboard are protected by middleware.
- **Reviews on three criteria**, with a "would recommend" flag, an optional comment and an option to post anonymously. Users can edit and delete their own reviews.
- **Moderation:** new reviews start as `pending`, and users can report schools and teachers.
- **Automatic ratings:** when a review changes, the teacher's rating is recalculated from all of their reviews, and the school's rating from its rated teachers.
- **Adding schools and teachers**, with school profile photos stored in Amazon S3.

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 15 (App Router), React 19 |
| Auth | NextAuth.js v4 (Google provider) |
| Database | MongoDB with Mongoose |
| File storage | Amazon S3 (AWS SDK v3) |
| State | Redux Toolkit |
| UI | Tailwind CSS, DaisyUI, Lucide icons |

## Project structure

```
app/            pages (Lithuanian routes) and API route handlers in app/api
lib/            database connection, auth options, rating recalculation, server actions
lib/modals/     Mongoose models: School, Teacher, Review, SchoolReport, TeacherReport
middleware.js   redirects signed-out users away from protected pages
```

## Running locally

```bash
npm install
npm run dev
```

Create a `.env.local` file with:

```
MONGODB_URI=
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NEXT_PUBLIC_AWS_S3_REGION=
NEXT_PUBLIC_AWS_S3_BUCKET_NAME=
NEXT_PUBLIC_AWS_S3_ACCESS_KEY_ID=
NEXT_PUBLIC_AWS_S3_SECRET_ACCESS_KEY=
```

Then open http://localhost:3000.
