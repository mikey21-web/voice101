# voice101

A multi-tenant voice-agent CRM: outbound and inbound AI calling, campaign orchestration, lead
scoring and routing, and the call analytics that sit on top of all of it.

The voice agent talks to real people; the platform around it is what makes those calls a
business process rather than a demo. Every call produces a transcript, a structured summary, a
score, and a timeline entry on the lead it belongs to.

## What it does

- **Campaigns and flows** - build a call flow once, attach a contact list, and run it. Flows are
  versioned and progress is tracked per contact, so a lead resumes where it stopped.
- **Agent configuration** - prompt, voice, language, tools and guardrails per agent, with a
  knowledge base the agent can retrieve from during a call.
- **Live calls** - realtime call state over WebSocket: who is on the line, what the agent just
  said, and what it is about to do.
- **Post-call processing** - transcript, summary, extracted fields, sentiment, and a quality
  review record for each call.
- **Lead lifecycle** - contacts, consent events, scoring rules and score history, routing rules,
  tasks, bookings, conversions, and nurture sequences.
- **Analytics** - call volume, connect and conversion rates, agent availability and shifts, plus
  saved reports that can be shared inside a tenant.
- **Multi-tenancy** - tenant isolation in the data model, role-based access from owner down to
  viewer, audit logs and an approvals queue for anything that changes state.

## Architecture

```
dashboard-v2/      React + TypeScript + Vite single-page app
backend/           NestJS API: Prisma, PostgreSQL, Redis, BullMQ, Socket.IO, Swagger
dograh/            voice engine integration (telephony + agent runtime)
moonshine-service/ speech-to-text service
piper-tts/         text-to-speech service
```

PostgreSQL carries `pgvector` for retrieval over the knowledge base. Redis and BullMQ handle
campaign fan-out and background jobs, so a campaign of thousands of contacts does not run inside
a request. Socket.IO carries realtime call state to the dashboard.

The call engine is deliberately separable: the backend owns campaigns, contacts, consent,
scoring, routing and analytics, and the voice stack behind it can be swapped without touching
that layer.

## Running it

```bash
cp .env.example .env          # set POSTGRES_PASSWORD and JWT_SECRET at minimum
docker compose up -d --build
```

That brings up PostgreSQL (with pgvector), Redis and the backend on port 3001. The dashboard runs
separately:

```bash
cd dashboard-v2
cp .env.example .env
npm install
npm run dev
```

API documentation is served by Swagger at `/api/docs` once the backend is up.

## Tests

```bash
cd backend && npm test              # unit
cd backend && npm run test:e2e      # end-to-end
cd backend && npm run test:integration
```

## Notes

- Consent is modelled explicitly (`ConsentEvent`) rather than assumed, because outbound calling
  without a consent trail is a compliance problem, not a feature gap.
- Every state-changing action that matters is written to the audit log, and the approvals queue
  exists so an agent can propose a change without being able to make it alone.
- The dashboard has its own notes in `dashboard-v2/design.md`.
