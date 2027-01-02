<p align="center">
  <a href="https://sezim-zhusupekova.ai.studio/"><img src="assets/profile-banner.gif" width="100%" alt="Sezim Zhusupekova — Full-stack developer · React, TypeScript, Node.js, PostgreSQL"></a>
</p>

**Full-stack developer · Bishkek, Kyrgyzstan**<br>
Open to remote **Junior Full Stack Developer** and **Software Engineer Intern** roles.

[Portfolio](https://sezim-zhusupekova.ai.studio/) · [Résumé (PDF)](https://zhusupekova.github.io/cv/Sezim-Zhusupekova-CV-EN.pdf) · [LinkedIn](https://www.linkedin.com/in/sezim-zhusupekova-18330a457/) · [Instagram](https://www.instagram.com/astreavellee/) · [На русском](https://github.com/zhusupekova/zhusupekova/blob/main/README.ru.md)

I build web applications with React, TypeScript, Node.js and PostgreSQL. I enjoy working on problems where different people act on the same data, from a team editing tasks to a courier completing a delivery.

## Three projects to explore

Architecture guides · [Vektor](https://github.com/zhusupekova/vektor-crm/blob/main/docs/engineering.md#implementation-guide) · [SyncFlow Hub](https://github.com/zhusupekova/syncflow-integrations/blob/main/docs/engineering.md#implementation-guide) · [Fetchy](https://github.com/zhusupekova/fetchy-delivery/blob/main/docs/engineering.md#implementation-guide)

### [Vektor](https://github.com/zhusupekova/vektor-crm) · Team CRM

What happens if a task update succeeds but its audit entry fails? I put both writes in one PostgreSQL transaction and tested that a failed log entry rolls back the edit.

[Task demo](https://zhusupekova.github.io/Vektor/) · [API reference](https://zhusupekova.github.io/Vektor/api-docs/) · [Database code](https://github.com/zhusupekova/vektor-crm/blob/main/src/db/taskWrites.ts) · [Permission and rollback tests](https://github.com/zhusupekova/vektor-crm/blob/main/tests/tasks.test.mjs) · [CI and coverage](https://github.com/zhusupekova/vektor-crm/actions)

### [SyncFlow Hub](https://github.com/zhusupekova/syncflow-integrations) · Payment sandbox

A payment provider can send the same event twice. I stored event IDs in SQLite to prevent duplicate fulfillment across restarts and added a retry queue for failed background jobs.

[Storefront demo](https://zhusupekova.github.io/SyncFlow-Hub/) · [Queue implementation](https://github.com/zhusupekova/syncflow-integrations/blob/main/server/queue.ts) · [Replay and recovery tests](https://github.com/zhusupekova/syncflow-integrations/blob/main/tests/payments.test.mjs) · [CI and coverage](https://github.com/zhusupekova/syncflow-integrations/actions)

### [Fetchy](https://github.com/zhusupekova/fetchy-delivery) · Delivery prototype

I connected the customer and courier views through shared browser state. Open the demo in two tabs of the same browser, complete a delivery in one and watch the pending count change in the other.

[Delivery demo](https://zhusupekova.github.io/Fetchy/) · [Shared state](https://github.com/zhusupekova/fetchy-delivery/blob/main/src/App.tsx) · [Two-tab browser test](https://github.com/zhusupekova/fetchy-delivery/blob/main/tests/preview.test.mjs)

<details>
<summary>Local setup and demo limits</summary>

The public demos run in the browser. For Vektor's PostgreSQL-backed API and SyncFlow's worker and SQLite ledger, follow the local setup in each repository. SyncFlow simulates payments without charging a card. In the public SyncFlow preview, server operations, including the E2E flow, are disabled.

</details>

## Frontend gallery

| [AK-TISH](https://github.com/zhusupekova/ak-tish-dental) | [Sezim’s Ramen](https://github.com/zhusupekova/ramen-3d) | [Atelier](https://github.com/zhusupekova/atelier-storefront) |
| --- | --- | --- |
| [![Dental site with a 3D tooth](https://raw.githubusercontent.com/zhusupekova/ak-tish-dental/main/docs/preview.jpg)](https://zhusupekova.github.io/AK-TISH/) | [![Interactive 3D ramen shop](https://raw.githubusercontent.com/zhusupekova/ramen-3d/main/docs/preview.jpg)](https://zhusupekova.github.io/Sezim-s-ramen/) | [![Fashion storefront](https://raw.githubusercontent.com/zhusupekova/atelier-storefront/main/docs/preview.jpg)](https://zhusupekova.github.io/Atelier/) |
| [Bilingual booking flow](https://zhusupekova.github.io/AK-TISH/) | [Explore the 3D scene](https://zhusupekova.github.io/Sezim-s-ramen/) | [Try the shopping bag](https://zhusupekova.github.io/Atelier/) |

## More source code

| Project | What to explore |
| --- | --- |
| [Turner](https://github.com/zhusupekova/turner-construction) | Sector filters and inquiry validation |
| [NovaDom](https://github.com/zhusupekova/novadom-estimator) | Renovation cost calculator in Kyrgyz som |
| [RelayBoard](https://github.com/zhusupekova/relayboard-realtime) | Live Kanban updates over WebSockets |
| [Ornament](https://github.com/zhusupekova/ornament-interiors) | Service catalog and consultation dialog |
| [JYLMAY](https://github.com/zhusupekova/jylmay-dental) | Interactive 3D tooth and appointment booking |
| [AutoDeutsche](https://github.com/zhusupekova/autodeutsche-service) | Vehicle-specific booking fields |
| [Yukie Natori Bishkek](https://github.com/zhusupekova/yukie-natori-salon) | Multilingual catalog, cart and booking |

---

I study Software Engineering at Kyrgyz State Technical University and expect to graduate in 2027. I speak Kyrgyz (native), Russian (fluent) and English (B2).
