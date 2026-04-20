# My Workflow 17

## Overview

A Salesforce pre-call preparation workflow that takes an attendee email and company domain, searches across Salesforce Leads, Contacts, and Opportunities, retrieves all associated tasks and activities, and uses GPT-4.1-mini to generate a concise interaction summary. This helps sales reps quickly understand the relationship history before a call. It routes results by record type (Lead, Contact, or Opportunity) and merges all activity data for the AI summary.

## How It Works

```
Set email + domain -> Search Salesforce (Leads, Contacts, Opportunities) -> Merge results -> Extract record details -> Route by type (Lead/Contact/Opportunity) -> Get tasks for each -> Merge all activities -> Extract and format interaction data -> GPT-4.1-mini summarize in 5-6 lines
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Set\nEmail + Domain"] --> B["Search SF Leads"]
    A --> C["Search SF Contacts"]
    A --> D["Search SF Opportunities"]
    B --> E["Merge All Results"]
    C --> E
    D --> E
    E --> F["Extract Record Details"]
    F --> G{"Record Type?"}
    G -- Lead --> H["Get Lead Tasks"]
    G -- Contact --> I["Get Contact Tasks"]
    G -- Opportunity --> J["Get Opp Tasks"]
    H --> K["Merge Activities"]
    I --> K
    J --> K
    K --> L["Format for AI"]
    L --> M["GPT-4.1-mini\nSummarize Interactions"]

    style A fill:#1B3A4B,color:#fff
    style E fill:#2C5F7C,color:#fff
    style K fill:#3D5A80,color:#fff
    style M fill:#274C36,color:#fff
```

## Integrations

- **Salesforce** - Lead, Contact, and Opportunity search with task retrieval
- **OpenAI (GPT-4.1-mini)** - Interaction summary generation

## Setup

1. Import `My_workflow_17.json` into your n8n instance.
2. Configure Salesforce OAuth2 and OpenAI credentials.
3. Set the attendee email and company domain in the Set node.
4. Execute manually or connect to a parent workflow.
