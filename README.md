# ReClaim

**An AI-native health-insurance operating system for healthcare providers — the entire provider-side revenue cycle, from patient intake to recovered dollars, in one connected, auditable workflow.**

<p>
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20pgvector-3FCF8E?logo=supabase&logoColor=white">
  <img alt="Tailwind CSS v4" src="https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Vercel AI SDK" src="https://img.shields.io/badge/Vercel%20AI%20SDK-6-000000?logo=vercel&logoColor=white">
  <img alt="Google Gemini" src="https://img.shields.io/badge/Google%20Gemini-multimodal-4285F4?logo=googlegemini&logoColor=white">
  <img alt="Zod" src="https://img.shields.io/badge/Zod-schema%20validation-3E67B1?logo=zod&logoColor=white">
  <img alt="Deployed on Vercel" src="https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white">
</p>

## What it does

Provider-side health insurance is a maze of disconnected tools, manual rework, and avoidable denials — and every dropped step is money the practice never collects. Eligibility lives in one portal, claim scrubbing in another, denials in a spreadsheet, and appeals in someone's inbox. Nobody can answer the only questions that matter: *what is covered, what is authorized, what should be paid, what is at risk, and what should happen next.*

ReClaim closes that loop. It manages the complete provider-side insurance lifecycle — intake, eligibility and benefits, prior authorization, claim authoring, clean-claim validation, submission, status, remittance, payment posting, denial prevention, denial management, cited appeals, secondary billing, audit, and revenue intelligence — as one connected, auditable system. Every claim and case carries a single, deterministic *next best action*, and every dollar figure is traceable back to canonical state.

> **Demo build:** payer connectivity runs against a deterministic **simulated clearinghouse** on **synthetic data** — no live clearinghouse, no real patient health information. This is clearly labeled in-app. Every stage works end-to-end; the connector is an interface, so swapping in a real clearinghouse is a drop-in replacement.

## How it works

The lifecycle, end to end:

```
Intake ─▶ Eligibility ─▶ Benefits ─▶ Prior auth ─▶ Claim authoring
       ─▶ Clean-claim scrub ─▶ Denial-risk score ─▶ Submit
       ─▶ Status (276/277) ─▶ Remittance (835) ─▶ Payment posting / A/R
       ─▶ [ Denial ─▶ Cited, verified appeal ─▶ Secondary billing / COB ]
       ─▶ Recovery
```

The architecture is built around one hard rule: **the machine decides, the model only assists.**

- **Deterministic engine (the source of truth).** Every verdict, risk score, next action, and dollar figure is a pure function of canonical state — clean-claim scrubbing, NCCI edits, MUE unit limits, medical-necessity checks, denial viability, patient-cost estimation, and A/R aging are all computed, never guessed. Financial ledgers are append-only and read-only to end users; re-importing the same remittance never double-posts.
- **LLM layer (extract, select, draft — nothing else).** Models read denial letters and EOBs (multimodal extraction), classify denials into a closed code set, and draft appeal prose. They never produce a verdict or a number.
- **Two-layer verification on anything an LLM writes.** A generated appeal must pass (1) citation set-membership — every claim traces to a retrieved source — and (2) a **cross-vendor entailment judge** drawn from a different model vendor than the drafter, which strikes any unsupported sentence before it ships.
- **Retrieval-grounded knowledge.** Appeals are grounded in real FDA drug-label indications, approval records, and appeal-rights regulation, retrieved via pgvector embeddings so the model argues from sources rather than memory.
- **Standards-native data plane.** A built-in X12 EDI toolkit parses and builds the real transaction sets (270/271 eligibility, 276/277 status, 278 prior auth, 835 remittance, 837 claims, including a secondary 837 for coordination of benefits).
- **Multi-tenant by construction.** Row-level security on every table keyed by organization; patient documents live in a private bucket behind short-lived signed URLs, with right-to-delete and a records-retention purge job.

Data flow, simplified:

```
EDI / documents ─▶ X12 + multimodal extraction ─▶ canonical Postgres state (RLS)
                                                          │
              deterministic engine ◀──────────────────────┤
              (verdicts · risk · $ · next action)          │
                          │                                │
                          ▼                                ▼
        retrieval-grounded LLM (draft) ─▶ 2-layer verify ─▶ operator workspace
                                                          (dashboard · queue · analytics)
```

## Highlights

- **Single next-best-action queue.** A deterministic orchestrator computes the one highest-value step per claim and case — submit, fix, appeal, recover an underpayment, or prevent a denial — so the worklist is never ambiguous.
- **Clean-claim scrubber with a denial-risk gate.** Required-field, code-validity, payer-rule, NCCI, MUE, and medical-necessity checks gate every claim from `draft → scrubbed → ready`, with a ranked pre-submission risk score and per-code documentation-readiness checklist.
- **Cited, verified appeals.** Appeals are drafted from real regulatory and clinical sources and machine-verified for citation grounding and entailment before a human ever sees them.
- **Self-learning denial prevention.** The system mines the organization's own denial history into payer × reason-code × procedure patterns, classifies which are preventable (with the fix), and proactively flags new drafts that match a known preventable pattern.
- **Underpayment recovery.** A contracted fee schedule prices every claim and surfaces the gap between what was contractually owed and what the payer actually paid.
- **Revenue intelligence.** Recovered dollars, dollars at risk, A/R aging, appeal win rate, clean-claim rate, first-pass yield, denial trends, cash-collection forecasting, and per-payer scorecards (denial rate, net collection rate, average days-to-pay).
- **Cost-tiered, cross-vendor model routing.** LLM calls route by task through a single gateway to cheap-but-capable models, with automatic fallback escalation and a PHI de-identification boundary on egress — vendor diversity is preserved so the entailment judge never shares a vendor with the drafter.
- **Optional empathetic voice.** A patient-facing appeal tool can speak its guidance aloud via a text-to-speech integration when enabled.
- **Production-grade UX.** A cohesive OKLCH design system (light + dark), a reusable searchable/sortable data table, a ⌘K command palette, KPI cards, and inline-SVG charts across two dozen operator screens.

## Tech stack

- **Framework:** Next.js 16 (App Router, React Server Components, Server Actions), React 19, TypeScript.
- **Data & auth:** Supabase — Postgres with pgvector, Storage, Auth, and row-level security; runtime schemas validated with Zod.
- **AI:** Vercel AI SDK with an OpenRouter gateway for cost-tiered, cross-vendor routing (Google Gemini for multimodal extraction, plus reasoning and judge tiers); retrieval via a lightweight on-device embedding model in development and a serverless embedding function in production; optional ElevenLabs text-to-speech.
- **Domain:** a from-scratch X12 EDI tokenizer/parser/builder for the core healthcare transaction sets.
- **UI:** Tailwind CSS v4, shadcn/ui (Radix primitives), Lucide icons.
- **Quality gates:** a deterministic engine regression suite (exact-match) plus an LLM-eval layer for classification, extraction, and citation-groundedness.
- **Deploy:** Vercel, with a Supabase Edge Function for production embeddings and a scheduled retention job.

## Run it

```bash
npm install && npm run dev   # http://localhost:3000
```

The marketing landing and the patient appeal tool are public; signing in opens the operator workspace (dashboard, action queue, worklist, deadlines, patients, eligibility, prior auth, claims, payments, A/R, underpayments, revenue cycle, secondary billing, analytics, forecasting, denial prevention, observability, compliance, and settings). A local environment file supplies the Supabase and model credentials.

## Status

Active, end-to-end working demo build on synthetic data with a simulated clearinghouse — every stage of the lifecycle is functional. The clearinghouse, model routes, and embedding provider are all interface-driven and environment-configurable, so moving from simulation to live integrations is a swap, not a rewrite.
