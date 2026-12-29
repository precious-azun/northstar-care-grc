# Precious People Care Group. Page One

Week 1 artifact by Precious Azun.

Precious People Care Group is a fictional organisation I created for my GRC learning. It is not a real employer. No real client, patient or staff information is used here.

My focus is healthcare and privacy GRC. I am also learning vendor risk and AI governance, with a human checking the work before it is used.

## What I learned in Week 1

GRC is documentation, analysis, fair hearing and collaboration with people. A person can specialise in governance or in compliance.

For Precious People Care Group, this means we write decisions down. We hear the people affected before a decision is final. One named person owns each decision and is accountable for it.

## Scope

Precious People Care Group is based in Alberta, Canada. My own job search is global and remote. Precious People Care Group stays Canadian so the care model is clear and believable.

Precious People Care Group runs residential homes for adults with disabilities. It also runs a day program and coordinates care, staffing and transportation.

The size is 6 homes and 1 day program site. There are about 90 staff and about 60 clients. This size sounds about right for the organisation I want to run one day.

This page covers client and staff records. It also covers scheduling, vendor systems, incident records and any AI tool staff may use.

Clinical diagnosis and treatment are out of scope. GRC supports safe operations. It does not replace clinicians.

## Precious People Care Group at a glance

This picture shows what Precious People Care Group does, the systems and sensitive information involved, the main risks, and how GRC and human checking protect people.

```mermaid
flowchart TB
    ORG["Precious People Care Group<br/>Alberta, Canada<br/>6 homes, 1 day program<br/>About 90 staff and 60 clients"]

    subgraph SERVICES["What we do"]
        direction LR
        HOME["Residential homes"]
        DAY["Day program"]
        COORD["Care, staffing and<br/>transport coordination"]
    end

    subgraph SYSTEMS["Systems we use"]
        direction LR
        SHARE["ShareVision<br/>care records"]
        SPARK["Sparkrock<br/>scheduling and finance"]
        M365["Microsoft 365"]
        DYN["Dynamics<br/>HR"]
    end

    subgraph DATA["Sensitive information"]
        direction LR
        CLIENT["Client names<br/>addresses and ID"]
        HEALTH["Health and disability<br/>records and incidents"]
        STAFF["Staff HR and<br/>payroll information"]
    end

    subgraph RISKS["Top risks"]
        direction LR
        EXPOSE["Client information<br/>is exposed"]
        SHADOW["Shadow AI<br/>Copilot or ChatGPT<br/>used without approval"]
        ACCESS["Former staff<br/>keep system access"]
    end

    subgraph GRC["How GRC protects people"]
        direction LR
        DOC["Write decisions down"]
        FAIR["Fair hearing for<br/>people affected"]
        OWNER["One named owner<br/>for each decision"]
        REVIEW["Privacy and vendor<br/>review before approval"]
    end

    subgraph DECIDE["Who decides"]
        direction TB
        BOARD["Board of Directors<br/>sets direction and risk appetite"]
        PRES["President<br/>accountable overall"]
        DIRECTORS["Director of Client Services and Director of Finance<br/>own risk in their areas<br/>Client Services Director is liable for incidents"]
        GRCLEAD["GRC Lead<br/>beside the President, checks evidence and escalates"]
        HRLEAD["HR Lead"]
        MANAGER["Client Services Manager<br/>liable for incidents"]
        COORDLEAD["Coordinators of Client Services<br/>coordinate incidents"]
        SUPERVISOR["Supervisors of Client Services<br/>respond first to incidents"]
        BOARD --> PRES
        PRES --> DIRECTORS
        PRES --> GRCLEAD
        PRES --> HRLEAD
        DIRECTORS --> MANAGER
        MANAGER --> COORDLEAD
        COORDLEAD --> SUPERVISOR
    end

    HUMAN["Human checker<br/>Checks every AI draft<br/>Can stop or override it<br/>No client information in public AI"]

    ORG --> SERVICES
    SERVICES --> SYSTEMS
    SYSTEMS -->|"hold"| DATA
    DATA -->|"must be protected from"| RISKS
    GRC -->|"controls"| RISKS
    DECIDE -->|"own and approve"| GRC
    SHADOW -->|"AI output is only a draft"| HUMAN
    HUMAN -->|"approved use only"| ORG

    classDef org fill:#14532d,stroke:#052e16,color:#ffffff,stroke-width:3px
    classDef service fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef system fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef data fill:#ffe4e6,stroke:#e11d48,color:#881337,stroke-width:2px
    classDef risk fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef grc fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef decide fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef human fill:#fef9c3,stroke:#ca8a04,color:#713f12,stroke-width:3px

    class ORG org
    class HOME,DAY,COORD service
    class SHARE,SPARK,M365,DYN system
    class CLIENT,HEALTH,STAFF data
    class EXPOSE,SHADOW,ACCESS risk
    class DOC,FAIR,OWNER,REVIEW grc
    class BOARD,PRES,DIRECTORS,GRCLEAD,HRLEAD,MANAGER,COORDLEAD,SUPERVISOR decide
    class HUMAN human

    style SERVICES fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    style SYSTEMS fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style DATA fill:#fff1f2,stroke:#e11d48,stroke-width:2px
    style RISKS fill:#fff7ed,stroke:#ea580c,stroke-width:2px
    style GRC fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px
    style DECIDE fill:#f0fdfa,stroke:#0f766e,stroke-width:2px
```

## Systems we use

| System | What it is for | Owner | Information it holds |
|---|---|---|---|
| ShareVision | Care records, client plans, notes and incidents | Director of Client Services, with the Client Services Manager day to day | Health and disability records, names, addresses and ID |
| Sparkrock | Scheduling and finance, shifts, invoicing and funding reports | Director of Finance | Staff scheduling, financial and funder information |
| Microsoft 365 | Email, documents and meetings | President, with the GRC Lead checking access | Internal work and some client references |
| Dynamics HR | HR, onboarding and training | HR Lead | Staff personal information and payroll related data |

## Sensitive information

Client information is our most sensitive information. This includes names, addresses, ID, health records, disability records, behaviour notes and incident records.

We also hold staff HR, scheduling and payroll information. We hold safeguarding reports and family contact details.

Client names, addresses and ID are high risk information. If this information is exposed, a client can be identified and harmed. Trust in Precious People Care Group would be lost. Protecting client information comes first.

## AI at Precious People Care Group today

Precious People Care Group does not use AI in care delivery. No AI decides care. No AI files notes. No AI sorts clients.

My concern is shadow AI. Staff may use Microsoft Copilot or ChatGPT on their own for ideas or drafting, without approval. A staff member could paste a client name, address, ID or note into a public AI tool. That would be a privacy breach, even if the person only wanted ideas faster.

Our rules are simple.

No client information goes into Copilot, ChatGPT or any public AI tool. This means no names, no addresses, no ID, no notes and no incident details.

Staff may ask for general ideas only. No client or staff details are allowed until a tool is formally approved.

AI output is only a draft. A named human checks it before it is used, filed or sent.

New AI tools must go through intake and approval before use. Not after.

| AI use | Status | Who checks it | Information allowed |
|---|---|---|---|
| Copilot or ChatGPT for general ideas | Shadow use. We govern it, we do not ignore it | The staff member using it. The Supervisor of Client Services checks, and the Coordinator of Client Services is accountable for the site | No client information |
| Note summarisation | Proposed only. Not in use | Shift lead approves before filing | Only after approval and privacy review |
| Scheduling support | Proposed only. Not in use | Coordinator of Client Services makes the final roster | Only after approval |
| Triage decision support | Proposed only. Not in use | Coordinator of Client Services or clinician decides | Only after approval and privacy review |

## Who decides

The Board of Directors is above the President. The Board sets direction and how much risk Precious People Care Group can accept. The Board does not run daily care.

The President is accountable overall. The Director of Client Services and the Director of Finance own risk in their areas. They sit at the same level. The GRC Lead sits beside the President, checks evidence, gives fair hearing and escalates concerns. The GRC Lead does not own the care or finance decision. The HR Lead owns hiring, onboarding, training records and offboarding access removal.

Under the Director of Client Services, the line is Client Services Manager, then Coordinators of Client Services, then Supervisors of Client Services. Supervisors run the day to day in the homes and day program. Coordinators coordinate staff, clients and sites. The Manager owns service delivery across sites.

| Decision | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Approve a new AI tool | GRC Lead | President | Director of Client Services, Director of Finance, HR Lead, Client Services Manager, Coordinators and people affected | Board of Directors if risk is high, Supervisors and all staff affected |
| Accept a risk | Director who owns the area | President | GRC Lead and people affected | Board of Directors if risk is high, Manager, Coordinators and Supervisors |
| Approve a vendor | GRC Lead with the Director who owns the area | President, or Director of Finance for finance vendors within approved limits | Director of Client Services, HR Lead and Privacy | Manager, Coordinators and Supervisors |
| Respond to an incident | Supervisor of Client Services first, Coordinator of Client Services coordinates | Client Services Manager and Director of Client Services are liable | GRC Lead, HR Lead and Privacy | President at once, Board of Directors if serious, family or funder if required |

For an incident, the Supervisor of Client Services responds first and the Coordinator of Client Services coordinates the response. The Client Services Manager and the Director of Client Services are liable for the outcome.

Fair hearing matters here. Before we accept a risk or approve a tool, we consult the people affected. We do not only inform them after the decision.

## Top 3 risks

1. Client information is exposed. This includes names, addresses and ID. It can happen if records are shared too widely, if a vendor has more access than needed, or if details are pasted into a public AI tool. The client can be identified and harmed. This is our top risk because client identity information is high risk. Owner: GRC Lead, with the Director of Client Services accountable for care records.

2. Staff use shadow AI without rules. Staff use Copilot or ChatGPT for ideas with no guidance. Sensitive details can leave Precious People Care Group systems and unchecked drafts can be used. Owner: Client Services Manager, with Coordinators and Supervisors enforcing the rule in each site.

3. Former staff keep system access. This can happen when an offboarding step is missed. The person could still reach sensitive records. Owner: HR Lead, with Coordinators confirming access is removed.

## AI intake

Before any new AI tool is approved, we record the owner and the purpose. We record what information it will use and how sensitive that information is. We record who checks the output and who can override it. We record the vendor, the risks, the approval decision and the date. We also record what would make us review the tool again.
