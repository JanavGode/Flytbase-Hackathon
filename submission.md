# Submission

# FlytBase AI Sales Copilot

## What I Built

I built an AI-powered Inbound Sales Copilot that automates enterprise
inbound lead qualification using a multi-agent AI workflow built in n8n.

The solution: - Extracts lead information - Qualifies the lead -
Researches the company - Generates sales strategy - Drafts a
personalized email - Produces an executive sales brief

## Architecture / Flow

``` mermaid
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
P --> Q[Dashboard]
```

## Why this Solves the Brief

The system automates manual inbound lead research by qualifying leads,
researching companies, recommending strategy, generating outreach, and
preparing executive summaries.

## Technology Stack

-   n8n
-   OpenAI
-   Gmail
-   Lovable
-   JavaScript

## Evidence from the Codebase

-   Multi-agent workflow
-   Structured AI prompts
-   JSON output parsers
-   Executive sales brief generation
-   Personalized email generation

## Demo / Results

-   Automated Gmail-triggered lead processing
-   AI-powered qualification
-   Company intelligence
-   Sales strategy generation
-   Personalized email
-   Executive sales brief

## Notes and Limitations

-   CRM integration pending
-   No persistent lead database
-   Authentication not implemented
