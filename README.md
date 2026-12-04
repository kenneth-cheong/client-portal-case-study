# A client portal for 386 agency clients: reports, approvals, proofs and chat in one sign-in

> Case study. The code is private (it belongs to my employer); this page describes what I built and how.

**Role:** designed and built it, including the migration from the old portal · **When:** 2026 · **Stack:** Node.js on AWS Lambda, MongoDB, S3 with signed links, CloudFront, Web Push (VAPID), vanilla JS front end

## The problem

Clients got their monthly reports as emailed PDFs, approved work by replying to email threads, and sent requests over WhatsApp to whoever they knew. Account managers spent hours a month assembling reports by hand, approvals got lost, and there was no single record of what a client had asked for or signed off.

## What I built

A portal where each client signs in to see their results, approve work, review proofs and raise requests, and a staff side where the agency manages it all.

| | |
|---|---|
| Clients on the portal | **386**, with **541 client users** |
| Monthly reports | **~200 automated**, live dashboards instead of emailed PDFs |
| Messages filed | **126K+** chat and WhatsApp messages attached to the right client |
| Old portal | data copied from its PostgreSQL database into MongoDB, then retired |

```mermaid
flowchart LR
  subgraph Clients
    C[Client users<br/>web + home-screen app]
  end
  subgraph Portal
    API[Portal API<br/>Node.js Lambda]
    DB[(MongoDB<br/>client portal db)]
    F[(S3: private files,<br/>signed links)]
    PU[Web Push]
  end
  subgraph Agency systems
    WF[Work app boards<br/>tasks, approvals]
    DBD[Dashboard Builder<br/>report snapshots]
    IN[Email + WhatsApp inbox]
  end
  C <--> API
  API --> DB
  API --> F
  API --> PU --> C
  WF -->|webhooks| API
  DBD -->|published reports| API
  IN -->|filed to the client| API
  CRM[New campaign rows] -->|hourly sync| API
```

## What clients see

- **"Needs you" first:** anything waiting on their approval, approvable in one tap.
- **Reports:** live dashboards replacing Looker Studio reports and emailed PDFs. Publishing freezes a snapshot, so a report doesn't change after the client has seen it.
- **Proofs:** images, documents and large videos (uploads up to 5 GB) to review and comment on.
- **Requests and chat** with the account team, with push notifications on phone and desktop.
- **Guided tour** on first visit, and plain-English statuses instead of internal board labels.

## Decisions worth explaining

- **Separate database from the agency's own data.** The portal keeps its own MongoDB database, so a client can only ever reach what was published to them.
- **Private files by default.** Attachments are served through short-lived signed links, not public URLs.
- **New clients set themselves up.** An hourly sync reads new campaign rows; when it can match one client by account or website domain it attaches the campaign, and when it isn't sure it asks a staff member rather than guessing.
- **Push without a dependency.** Web Push is implemented with Node's built-in crypto, and each device has its own on/off switch.
- **For clients whose IT blocks the portal**, reports can be delivered by email as PDFs instead.

## Result

Reports, approvals, proofs and conversations for 386 clients now live in one place with a clear record of who asked for and approved what, and account managers no longer assemble monthly reports by hand.
