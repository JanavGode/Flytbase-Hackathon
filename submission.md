# Submission

# FlytBase AI Sales Copilot

## What I Built

I built an AI-powered Inbound Sales Copilot that automates the entire lead qualification workflow for enterprise inbound sales.

The solution continuously monitors incoming Gmail inquiries and executes a multi-agent AI workflow built in n8n. Instead of requiring a Business Development Representative (BDR) to manually research every lead, the system automatically:

- Extracts and qualifies lead information
- Researches the company
- Identifies business pain points
- Recommends a Go-To-Market strategy
- Generates a personalized outreach email
- Produces an executive-ready sales brief

A modern dashboard built using Lovable presents all generated insights in a structured interface.

---

# Architecture / Flow

```mermaid
flowchart TD

A[Inbound Gmail Lead] --> B[Gmail Trigger]

B --> C[Initialize Lead Context]

C --> D[Populate Email Context]

D --> E[Lead Intelligence Agent]

E --> F[Merge Lead Intelligence]

F --> G[Company Research]

G --> H[Company Intelligence Agent]

H --> I[Attach Company Intelligence]

I --> J[Sales Strategy Agent]

J --> K[Attach Sales Strategy]

K --> L[Personalized Email Agent]

L --> M[Attach Personalized Email]

M --> N[Executive Sales Brief Agent]

N --> O[Attach Final Sales Brief]

O --> P[Build Final API Response]

P --> Q[Sales Copilot Dashboard]
```

---

# Why this Solves the Brief

The solution directly addresses the problem of reducing manual effort during inbound lead qualification.

Instead of requiring sales representatives to:

- Read every inbound email
- Research the prospect
- Research the company
- Understand buying intent
- Decide the sales strategy
- Draft a personalized reply

the system completes these tasks automatically using specialized AI agents.

This enables faster response times, better lead prioritization, and consistent sales recommendations.

---

# AI Agent Architecture

## Lead Intelligence Agent

Responsibilities:

- Extract contact details
- Identify company
- Detect industry
- Infer buying intent
- Estimate lead score
- Identify pain points
- Determine buying stage

Outputs:

- Lead Profile
- Qualification Score
- Buying Intent
- Confidence Score

---

## Company Intelligence Agent

Responsibilities:

- Research company background
- Summarize business
- Identify operational context
- Match FlytBase capabilities
- Recommend relevant case study

Outputs:

- Company Summary
- Industry Context
- Relevant Capabilities
- Case Study Recommendation

---

## Sales Strategy Agent

Responsibilities:

- Determine GTM Motion
- Recommend sales approach
- Generate discovery questions
- Highlight risk factors
- Recommend next action

Outputs:

- GTM Motion
- Discovery Questions
- Next Best Action
- Risk Analysis

---

## Personalized Email Agent

Responsibilities:

- Generate personalized outbound email
- Tailor messaging based on company research
- Include relevant value proposition
- Produce meeting CTA

Outputs:

- Email Subject
- Personalized Email Body

---

## Executive Sales Brief Agent

Responsibilities:

Generate a concise executive summary for the Account Executive before the discovery call.

Outputs:

- Lead Summary
- Company Summary
- Opportunity Assessment
- Risks
- Recommended Demo Focus
- Meeting Objective

---

# Technology Stack

Automation

- n8n

AI

- OpenAI GPT Models
- Structured Output Parsing

Email

- Gmail Trigger

Frontend

- Lovable

Languages

- JavaScript
- JSON

---

# Evidence from the Codebase

The repository contains:

- Complete multi-agent n8n workflow
- Structured AI prompts
- JSON output parsers
- Context propagation across agents
- Dashboard implementation
- Executive brief generation
- Personalized email generation
- Company intelligence pipeline

The workflow demonstrates sequential AI reasoning where each agent enriches the lead context before passing it to the next stage.

---

# Demo / Results

The implemented system successfully demonstrates:

- Automatic processing of inbound Gmail leads
- AI-powered lead qualification
- Company intelligence generation
- Sales strategy recommendation
- GTM motion recommendation
- Personalized sales email generation
- Executive sales brief creation
- Dashboard visualization of generated insights

---

# Design Decisions

- Adopted a modular multi-agent architecture instead of a single LLM prompt to improve maintainability and separation of responsibilities.
- Used structured JSON outputs between agents to ensure predictable downstream processing.
- Chose Gmail as the trigger to model a realistic inbound sales workflow.
- Built the dashboard separately to present generated insights in a sales-friendly format.

---

# Current Limitations

- Company research quality depends on available input and AI inference.
- CRM integration is not yet implemented.
- Persistent storage for historical leads is not included.
- Authentication and multi-user support are outside the current MVP scope.

---

# Future Improvements

- Salesforce / HubSpot integration
- Supabase-backed lead history
- Outlook support
- Slack notifications
- Multi-user authentication
- Analytics dashboard
- Automated follow-up sequences
- RAG-based case study retrieval
- CRM synchronization

---

# Conclusion

This project demonstrates an end-to-end AI Sales Copilot capable of transforming inbound emails into actionable sales intelligence. By combining Gmail automation, a multi-agent AI workflow in n8n, structured reasoning, and a modern dashboard, the solution significantly reduces manual effort while improving the speed and quality of enterprise inbound lead qualification.