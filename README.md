# N8N AI Agents Portfolio

20 production-grade N8N workflows covering real-world business automation across 14 industries. Each workflow is importable directly into N8N (self-hosted or cloud) and uses Claude AI as the reasoning engine.

## How to Import

1. Open your N8N instance
2. Go to Workflows -> Import from File
3. Select any `.json` file from this folder
4. Update credentials (Anthropic API key, Slack, SMTP, etc.)
5. Activate the workflow

## Credentials Required

Most workflows need some combination of:
- Anthropic API key (for Claude nodes)
- Slack webhook URL (for alerts)
- SMTP credentials (for email delivery)
- Twilio (for SMS, workflows 2 and 4)
- Google Sheets OAuth (workflow 3)

---

## The 20 Workflows

### Industry Operations

| # | File | Industry | Core Problem Solved |
|---|------|----------|---------------------|
| 01 | `01_construction_site_safety_agent.json` | Construction | Computer-vision safety alerts + AI schedule rescheduling |
| 02 | `02_dental_appointment_agent.json` | Dental/Healthcare | Insurance verification + appointment booking + reminders |
| 03 | `03_lease_abstraction_agent.json` | Real Estate | Lease abstraction in 7 min, 95% accuracy, escalation routing |
| 04 | `04_nursing_home_patient_monitor.json` | Nursing/Healthcare | Virtual nursing layer — vitals monitoring with human-in-loop |
| 05 | `05_amazon_inventory_replenishment.json` | Retail/Grocery | Predictive inventory replenishment with weather demand signals |
| 06 | `06_spotify_playlist_agent.json` | Music Streaming | Context-aware playlist generation using 100+ taste signals |
| 07 | `07_cybersecurity_soc_triage.json` | Cybersecurity | SOC Tier-1 triage with VirusTotal + AbuseIPDB enrichment |
| 08 | `08_netflix_content_ops.json` | Video Streaming | Content metadata enrichment + member re-engagement campaigns |
| 09 | `09_ai_company_eval_pipeline.json` | AI/ML Companies | Model evaluation CI gate — blocks PR if metric regresses |
| 10 | `10_ecommerce_customer_support.json` | E-Commerce | AI support triage — auto-resolves 70%+, escalates rest |

### Cross-Industry Business Operations

| # | File | Domain | Core Problem Solved |
|---|------|--------|---------------------|
| 11 | `11_hr_recruiting_agent.json` | Human Resources | Resume screening + candidate scoring + interview prep |
| 12 | `12_legal_contract_review.json` | Legal | Contract risk scoring, clause extraction, attorney routing |
| 13 | `13_social_media_content_agent.json` | Marketing | Daily multi-platform content generation per brand calendar |
| 14 | `14_finance_expense_audit.json` | Finance | Expense policy compliance + fraud detection + CFO reports |
| 15 | `15_real_estate_lead_agent.json` | Real Estate Sales | Lead scoring + personalized follow-up sequence generation |
| 16 | `16_supply_chain_disruption.json` | Operations | Supply chain disruption monitoring + alternative sourcing |
| 17 | `17_insurance_claims_agent.json` | Insurance | Claims processing + fraud risk scoring + auto-approval |
| 18 | `18_manufacturing_predictive_maintenance.json` | Manufacturing | IIoT sensor analysis + failure prediction + maintenance scheduling |
| 19 | `19_startup_investor_research.json` | Venture Capital | Investor fit scoring + personalized cold outreach drafts |
| 20 | `20_multi_agent_research_pipeline.json` | General AI | Orchestrator → 5 specialist agents → synthesis → report delivery |

---

## Architecture Pattern

Each workflow follows the same high-level pattern:

```
Trigger (webhook / schedule)
  --> Parse & Enrich (Code node: normalize inputs, add context)
    --> Intelligence Layer (Claude API: reason, classify, generate)
      --> Parse Response (Code node: extract structured JSON)
        --> Decision Router (IF node: route by confidence/severity)
          --> Actions (Slack / Email / CRM / API / Database)
            --> Response (webhook response or Slack confirmation)
```

The Claude nodes use a consistent pattern:
- System prompt defines the agent persona and expertise
- User message provides structured context (never raw unstructured data)
- Response format is always explicit JSON schema
- Code nodes parse the JSON and handle failures gracefully

## Human-in-the-Loop Workflows

Workflows 04, 07, and 09 implement explicit HITL gates:
- AI classifies and recommends but never auto-executes high-stakes actions
- Human receives full context package before confirmation
- Audit trail logged regardless of human decision
- Feedback loop designed so human decisions improve future routing

## Credential Setup Guide

Replace these placeholders in the workflow JSON before importing:

```
YOUR_SLACK_WEBHOOK       -> https://hooks.slack.com/services/XXX/YYY/ZZZ
YOUR_AIRTABLE_BASE_ID   -> appXXXXXXXXXXXXXX
YOUR_GOOGLE_SHEET_ID    -> 1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms
YOUR_OPENWEATHER_KEY    -> your OpenWeatherMap API key
anthropic-creds          -> Anthropic credential in N8N with your API key
slack-creds              -> Slack credential in N8N
smtp-creds               -> SMTP credential in N8N
twilio-creds             -> Twilio credential in N8N
```

## Workflow 20: Multi-Agent Pattern

The research pipeline (workflow 20) demonstrates the orchestrator-worker pattern:

```
Request
  --> Orchestrator Agent (Claude): decomposes into 5 specialist tasks
    --> [parallel] Market Analyst Agent (Claude)
    --> [parallel] Technical Researcher Agent (Claude)
    --> [parallel] Competitive Intelligence Agent (Claude)
    --> [parallel] Data Analyst Agent (Claude)
    --> [parallel] Strategic Advisor Agent (Claude)
  --> Collect Results
  --> Synthesis Agent (Claude): integrates findings into coherent report
  --> Email delivery of full structured report
```

This pattern is directly applicable to: market research automation, due diligence pipelines, competitive intelligence platforms, and enterprise knowledge management systems.

---

## Contact

Mansi Mengde | mansimengde17@gmail.com | github.com/mansimengde17
