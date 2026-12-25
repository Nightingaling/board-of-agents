# Board Of Agents

<img width="2752" height="1536" alt="Project Image" src="https://github.com/user-attachments/assets/42768919-6234-4c24-ab40-52224df9a3b1" />

Board Of Agents is an AI-powered decision-support application that turns weekly business metrics into actionable leadership guidance. Four virtual advisors—a CFO, CMO, COO, and Head of Strategy—analyze the same brief in parallel. A Chief of Staff then synthesizes their perspectives into an action-oriented summary while preserving meaningful disagreement.

## Hackathon

Built and submitted for the **AI Thinkerers x Tencent Cloud Hackathon: Agent Development Challenge**.

## Features

- Four specialized AI advisors with distinct priorities and decision frameworks.
- Parallel analysis with live token streaming.
- Chief of Staff synthesis after advisor responses finish, preserving dissent rather than forcing consensus.
- Example briefs for DTC, B2B SaaS, and local business scenarios.
- Advisor availability, response-time, and word-count indicators.
- Graceful fallback mode without an OpenAI API key, plus retry and error states.
- Responsive desktop and mobile interface.

## How It Works

1. The user submits an industry and current business metrics to `POST /api/board`.
2. The CFO, CMO, COO, and Head of Strategy analyze the brief concurrently.
3. Advisor responses stream to the browser as newline-delimited JSON (NDJSON).
4. The Chief of Staff receives available advisor transcripts and generates a final brief.
5. The final recommendations stream back to the user, including areas of disagreement.

## Technology Stack

- Next.js 16 with the App Router, React 19, and TypeScript in strict mode
- Tailwind CSS 4
- OpenAI Chat Completions API
- Streaming Web APIs using `ReadableStream`
- ESLint with Next.js Core Web Vitals and TypeScript rules

## Getting Started

Requirements: Node.js 20 or later and npm. An OpenAI API key is optional; without one, deterministic fallback responses demonstrate the workflow.

```bash
npm install
```

Create `.env.local` for live AI analysis:

```dotenv
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini
```

Run locally:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Reliability Notes

Advisor requests run independently; an unavailable advisor does not stop the remaining responses. OpenAI requests use a 10-second timeout, and advisor and synthesis outputs are length-limited. Board sessions are not persisted. The application currently has no authentication, authorization, rate limiting, or audit log; add appropriate controls before exposing it to untrusted users or sensitive business data.

## License

This project is available under the [MIT License](../LICENSE).
