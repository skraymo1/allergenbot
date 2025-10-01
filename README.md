# AllergenBot

AllergenBot is a small collection of AI agents designed to provide comprehensive, verifiable information about allergens. The agents were developed to run within Azure AI Foundry and are intended to work together via an orchestrator to gather, verify, and return authoritative allergen data.

This repository contains the agent definitions and notes used during development.

## Agents

There are three connected agents in this project:

- Allergen Bot
  - Deployment: gpt-4.1
  - Description: Provides comprehensive allergen information.
  - Instructions: Act as an allergen lookup tool. For each allergen queried, return these fields: Allergen Name, Source Species, Known Clinical Relevance (severity, symptoms, risk groups), Common Exposure Routes (ingestion, inhalation, contact), Regional Prevalence. Do not fabricate data — return "Unknown" when a field is not available.
  - Temperature: 1
  - Top P: 0.01

- WebSite Bot
  - Deployment: gpt-4.o
  - Description: Website reader and verifier.
  - Instructions: Use the Bing Custom Search every time. Provide a complete list of allergens found on websites, verify data against the allergen encyclopedia, remove unverifiable items, and return valid URLs alongside the data.
  - Knowledge: Grounding with Bing Custom Search
  - Temperature: 0.2
  - Top P: 1

- Orchestrator Bot
  - Deployment: gpt-4.1
  - Description: Routes queries to the appropriate agents and formats results.
  - Instructions: On a query: 1) send it to Allergen Bot; 2) forward the query and Allergen Bot results to WebSite Bot for validation; 3) output the validated results from WebSite Bot.
  - Connected Agents: Allergen Bot, WebSite Bot
  - Temperature: 0.2
  - Top P: 1

## Tools & Integrations

- Knowledge / Grounding: A Bing Custom Grounding tool is used for web grounding and verification.
- Browser automation: A test was tried using the Browser automation tool and Playwright. See Microsoft Docs samples for reference: https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/browser-automation-samples

## Usage

These agents were built to run inside Azure AI Foundry. Typical flow (handled by the Orchestrator Bot):

1. A user query arrives.
2. Orchestrator sends the query to Allergen Bot to produce a comprehensive allergen report.
3. Orchestrator forwards the query and Allergen Bot output to WebSite Bot, which verifies facts against web sources and the allergen encyclopedia.
4. WebSite Bot returns verified results (with URLs) which the Orchestrator returns to the user.

Notes:
- WebSite Bot MUST use Bing Custom Search for each call.
- Do not include unverifiable or fabricated claims in the final output.

## Development Notes

- These definitions used higher temperature for broad/comprehensive data generation from Allergen Bot and lower temperature for verification/consistency in WebSite and Orchestrator bots.
- When implementing the agents in Azure AI Foundry, wire the Bing Custom Search grounding tool to WebSite Bot and ensure appropriate credentials and rate limiting.

