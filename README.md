# FlytBase AI Sales Copilot

## Overview

FlytBase AI Sales Copilot is an AI-powered inbound sales assistant that automatically analyzes enterprise inbound emails and generates actionable sales intelligence for Business Development Representatives (BDRs).

Instead of manually researching every lead, the system performs multi-agent AI analysis to identify buying intent, company context, pain points, recommended sales strategy, personalized outreach, and an executive sales brief.

---

## Features

- Automated inbound email processing
- AI Lead Qualification
- Company Intelligence Research
- Sales Strategy Generation
- Personalized Sales Email Drafting
- Executive Sales Brief Generation
- Modern dashboard built with Lovable
- Multi-agent AI workflow using n8n

---

## Architecture

```
Incoming Email
      │
      ▼
 Gmail Trigger
      │
      ▼
 Lead Intelligence Agent
      │
      ▼
 Company Research
      │
      ▼
 Company Intelligence Agent
      │
      ▼
 Sales Strategy Agent
      │
      ▼
 Personalized Email Agent
      │
      ▼
 Executive Sales Brief Agent
      │
      ▼
 Dashboard
```

---

## Tech Stack

Frontend
- Lovable
- React
- TypeScript

Automation
- n8n

AI
- OpenAI GPT Models
- Structured Output Parsers

Email
- Gmail Trigger

Languages
- JavaScript
- JSON

---

## AI Agents

### Lead Intelligence Agent

Extracts

- Contact Information
- Company
- Industry
- Buying Intent
- Lead Score
- Pain Points
- Use Case

---

### Company Intelligence Agent

Generates

- Company Summary
- Market Position
- Recent Developments
- Operational Context

---

### Sales Strategy Agent

Generates

- Priority
- Key Pain Points
- Recommended Pitch
- Competitive Positioning
- Next Steps

---

### Personalized Email Agent

Creates

- Personalized sales email
- Value proposition
- Call to action

---

### Executive Sales Brief Agent

Creates an executive-ready summary including

- Lead Summary
- Company Summary
- Opportunity
- Risk
- Recommended Action

---

## Workflow

The workflow is implemented inside n8n using multiple AI agents connected sequentially.

```
Gmail Trigger
↓

Initialize Context
↓

Populate Email Context
↓

Lead Intelligence

↓

Company Research

↓

Company Intelligence

↓

Sales Strategy

↓

Personalized Email

↓

Executive Sales Brief

↓

API Response
```

---

## Future Improvements

- CRM Integration
- Supabase persistence
- Slack Notifications
- Multi-user Dashboard
- Analytics
- Lead History

---

## Team

Janav Gode

BITS Pilani Goa Campus

Hackathon Submission
