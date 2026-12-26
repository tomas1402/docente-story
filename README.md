# Docente (March to October 2026)

Docente was an AI assistant for teachers in Argentina. I designed it, built it and launched it on my own. It ran in production with real users, and in October 2026 I shut it down.

This repository only tells the story. The code stays private because it was built around real people's data.

## What it did

- Chat with an assistant that knew the teacher's courses and the Argentine curriculum.
- Lesson plans, with adaptations for students who needed them.
- Classroom resources: illustrated sheets, comics, worksheets and diplomas, ready to print.
- Short educational videos, with script, voice, images and editing generated from a topic.

## How it was built

| Part | Choice |
|---|---|
| Backend | Go |
| Web | Next.js, React, TypeScript |
| Data | PostgreSQL with pgvector for the assistant's memory, Redis |
| Video | Remotion in its own container |
| Payments | Mercado Pago |
| Hosting | Docker on a single server, deployed with Coolify |

Images and videos take minutes, so they ran as background jobs with a concurrency limit for each type of work.

## How it ended

Before turning off the backend I built one last tool. It put together a copy of each user's data and emailed it to them. The site became a farewell page.

---

More about my work: [tomaspichierri.com](https://tomaspichierri.com)
