<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4" title="Play Behind One Click · 2 minutes 20 seconds">
    <picture>
      <source media="(max-width: 680px)" srcset="./assets/Episode-mobile.webp">
      <img src="./assets/Episode.webp" width="100%" alt="Sanjeev Karthick · Backend engineer and applied AI developer. How I built one-click checkout on www.samsung.com/us. 30% less checkout time. Watch the 2 minute 20 second episode.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4"><strong>▶ Play Behind One Click</strong></a> &nbsp; · &nbsp;
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=80.049">Skip to the backend</a> &nbsp; · &nbsp;
  <a href="#applied-ai">Projects</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">LinkedIn ↗</a>
</p>

I’m **Sanjeev Karthick**. I spent 3+ years building cart, checkout and product catalog services for [Samsung’s US online store](https://www.samsung.com/us/). I led the design and development of **one-click checkout** for returning shoppers. It cut checkout time by **30%** and contributed **$6M+ in annual revenue**.

### She remembered the phone. She forgot the case.

[On Friday](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=9.55), Maya buys a lavender Galaxy Z Fold8 and chooses to save her address and payment method. [On Monday](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=20.638), she comes back for a case. She can check the apartment number, edit either detail or order in one click.

In the animated podcast, Maya and host Lena ask [why those extra fields matter](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=41.987), [what changed at Samsung](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=54.949) and [how to avoid a duplicate order when a connection drops](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=65.142).

<sub>Fictional conversation with two synthetic voices and illustrative screens. &nbsp; <a href="./assets/Transcript.md">Transcript and research sources</a> &nbsp; · &nbsp; <a href="https://github.com/Sanjeev-Karthick/Sanjeev-Karthick/raw/36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4">Download MP4</a></sub>

<details>
<summary><strong>What did other sites measure?</strong> · Checkout effort, conversion and time</summary>

[Baymard’s 2024 research](https://baymard.com/research-articles/checkout-flow-average-form-fields) found an average of **11.3 fields** per checkout. How much a shopper has to enter can matter more than how many pages they visit.

In a [separate Stripe A/B test](https://stripe.com/gb/sessions/2024/a-look-under-stripes-hood-using-data-to-demystify-payments), businesses with many repeat customers saw an average **14% relative increase in returning-user conversion** when they offered Link. Stripe measured how often returning shoppers completed a purchase. My **30%** figure measures the reduction in checkout time at Samsung US.

</details>

## Engineering

| Episode chapter | What I changed | Result |
| :--- | :--- | :--- |
| [01:23 · Cart](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=83.393) | I generated order IDs in advance. At 15,000 requests/min, a cart could skip a locked row and claim a free ID instead of waiting. | **80 ms** faster cart creation |
| [01:40 · Orders](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=99.75) | I ran independent service calls and fraud checks in parallel, then joined the results before the order proceeded. | **7% higher throughput** at 7,000 requests/min |
| [01:51 · Alerts](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=111.405) | I moved back-in-stock alerts to a background queue. Workers reused cached product data across notifications. | **3× faster** processing |
| [02:00 · Listings](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@36d1aa600676b3e801a4dbe69131266e62ad2cff/assets/Behind-One-Click.mp4#t=119.714) | I used Playwright to read listings at partner retailers, including Best Buy, and a language model to flag mismatches for review. | **10 hours saved** each week |


## Applied AI

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket"><img src="./assets/bucket-preview.webp" width="375" alt="Open Agent Bucket. Search S3 files through REST or MCP and trace matches to the source."></a>
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant"><img src="./assets/equity-preview.webp" width="375" alt="Open Equity Research Assistant. Combine market data, filings and news into a research brief with sources."></a>
</p>

<details>
<summary><strong>Agent Bucket</strong> · Which file explains how to rotate access keys?</summary>

I built a search service for S3-compatible storage. It indexes passages in LanceDB and returns the source URI with each match. Agents can call the read-only `search_objects` tool through MCP. People can search from a web console or the REST API.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

</details>

<details>
<summary><strong>Equity Research Assistant</strong> · How did Apple’s share price move last week, and what news came out?</summary>

I used Amazon Bedrock to coordinate agents that retrieve prices through Lambda, search news and filings, and combine the findings into a brief with sources. A session ID keeps follow-up questions in context.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

</details>

> **[AI Checkout Pilot ↗](https://www.linkedin.com/posts/activity-7387182033858600960-xOYV) · 2nd place among 50+ teams**  
> At Samsung’s 2025 US E-Commerce AI Hackathon, my team used RAG and MCP to guide shoppers through checkout and resolve minor cart issues automatically.

## Tools I work with

**Services** &nbsp; TypeScript, Node.js, Java, Spring Boot, Python  
**Storage and messaging** &nbsp; PostgreSQL, CockroachDB, Redis, RabbitMQ  
**AI and infrastructure** &nbsp; Amazon Bedrock, OpenSearch, MCP, AWS, Docker, Playwright  
**Observability** &nbsp; New Relic, Grafana

---

**Sanjeev Karthick** · B.E. Computer Science and Engineering, College of Engineering, Guindy, Anna University

[Connect on LinkedIn](https://www.linkedin.com/in/sanjeev-karthick/) · [Explore my repositories](https://github.com/Sanjeev-Karthick?tab=repositories&type=public)

