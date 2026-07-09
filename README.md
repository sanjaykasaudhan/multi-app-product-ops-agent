 Multi-app-product-ops-agent
“AI Product Ops integration layer and agents demo across CRM, support, PM, and comms tools.”

What this implements

- ntegration layer:
  - Mock connectors for Salesforce, HubSpot, Zendesk, Jira, and Slack.
  - Unified schema with canonical entities (Company, Ticket, Task, FeatureModule, Order, Event).

- Product Ops agents:
  - `FeatureAdoptionAgent`:
    - Syncs features from Jira and tickets from Zendesk.
    - Computes ticket counts per feature (proxy for feedback and issues).
    - Produces a Slack-style summary for Product Ops.
  - `IncidentTriageAgent`:
    - Finds P1/outage tickets based on tags.
    - Escalates via a Slack-style summary to an incident channel.

How to use

1. Adjust environment variables at the top if you want to call real APIs.
2. Run all cells in order.
3. Review:
   - The DataFrame view for feature feedback.
   - The printed Slack summaries for high-level insights.

AI & grounding extensions (conceptual)

Given a real environment, I would:

- Add AI-powered:
  - Sentiment classification and urgency scoring per ticket.
  - Semantic matching between ticket text and feature descriptions.
  - Natural language query interface that generates queries over the unified data.
- Add a verifier agent that re-runs metric queries before publishing summaries, reducing the risk of hallucinated analytics.
