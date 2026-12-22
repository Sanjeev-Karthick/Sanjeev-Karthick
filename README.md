![Sanjeev Karthick — Software Engineer • Backend systems and applied AI • 3+ years of engineering experience at Samsung](./portfolio.svg)

<p align="center">
  <a href="#projects"><strong>Projects</strong></a>　 /　 <a href="#engineering"><strong>Engineering stories</strong></a>　 /　 <a href="#stack"><strong>Stack</strong></a>　 /　 <a href="https://www.linkedin.com/in/sanjeev-karthick/"><strong>LinkedIn ↗</strong></a>
</p>

I build backend systems and AI applications. I have **3+ years of experience** building high-traffic cart and checkout services for [Samsung’s US online store](https://www.samsung.com/us/). My AI projects help agents search files and work with live data.

<table>
<tr>
<td align="center" width="33%"><h2>30%</h2>less time at checkout</td>
<td align="center" width="34%"><h2>80 ms</h2>faster cart creation</td>
<td align="center" width="33%"><h2>3×</h2>faster stock notifications</td>
</tr>
</table>

## Projects

<table>
<tr>
<td width="50%" valign="top">
<sub>01　/　RETRIEVAL</sub>
<h3><a href="https://github.com/Sanjeev-Karthick/agent-bucket">Agent Bucket ↗</a></h3>
<p>Search an existing S3 bucket without moving the original files. Agents can retrieve passages and trace each one back to its source.</p>
<p><code>Python</code> <code>FastAPI</code> <code>MCP</code></p>
<details>
<summary><strong>Follow a search request</strong></summary>
<p>Sync a bucket prefix once. Agent Bucket extracts text and builds a local index. A query through REST, MCP or the web console returns matching passages with source references.</p>
<p><em>Developer preview · single node</em></p>
</details>
</td>
<td width="50%" valign="top">
<sub>02　/　MULTI-AGENT AI</sub>
<h3><a href="https://github.com/Sanjeev-Karthick/equity-research-assistant">Equity Research Assistant ↗</a></h3>
<p>Ask a question about a stock. A supervisor coordinates specialist agents to combine news, company fundamentals and live market data.</p>
<p><code>Bedrock</code> <code>OpenSearch</code> <code>Lambda</code></p>
<details>
<summary><strong>Explore the architecture</strong></summary>
<p><a href="https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/architecture.png">System diagram ↗</a> · <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md">API examples ↗</a></p>
<p>Send a question to <code>POST /research</code>. The supervisor delegates research and a summarization agent brings the findings together.</p>
</details>
</td>
</tr>
</table>

> 🏆 **AI Checkout Pilot · 2nd place out of 50+ teams**  
> Samsung US E-Commerce AI Hackathon 2025  
> I built an assistant that used RAG and MCP to help shoppers resolve cart and checkout issues in real time.

## Engineering

*Pick a result to see how I got there.*

<details>
<summary><strong>30% less checkout time</strong>　·　One-click checkout</summary>

I led the design and implementation of one-click checkout for returning customers. The goal was to make a repeat purchase take fewer steps.

</details>

<details>
<summary><strong>80 ms off cart creation</strong>　·　Database contention</summary>

At **15,000 requests/min**, requests competed for order IDs. I precomputed IDs and used non-blocking row locks so competing requests could claim different IDs. Cart creation latency dropped **15%**.

</details>

<details>
<summary><strong>7% higher Place Order throughput</strong>　·　Parallel execution</summary>

I identified which service calls and fraud checks could run independently, started them in parallel and joined their results before proceeding. The Place Order API handled **7% more throughput** at a peak load of **7,000 requests/min**.

</details>

<details>
<summary><strong>3× faster notification processing</strong>　·　Queues and caching</summary>

When products came back in stock, notification jobs repeatedly fetched the same data. I moved the jobs to an asynchronous queue and cached frequent lookups.

</details>

<details>
<summary><strong>10 hours saved every week</strong>　·　Browser automation</summary>

I used Playwright to collect product content from partner retailers, including Best Buy, and an LLM to automate checks the operations team had been doing manually.

</details>

## Stack

| Area | Tools I use |
| --- | --- |
| Backend | `TypeScript` `Node.js` `Java` `Spring Boot` `Python` |
| Data & messaging | `PostgreSQL` `CockroachDB` `Redis` `RabbitMQ` |
| Applied AI | `Amazon Bedrock` `RAG` `MCP` `Playwright` |
| Infrastructure | `AWS` `Docker` `New Relic` `Grafana` |

<sub>B.E. Computer Science and Engineering · College of Engineering, Guindy · Anna University</sub>

[Explore public repositories ↗](https://github.com/Sanjeev-Karthick?tab=repositories&type=public)　 ·　 [Connect on LinkedIn ↗](https://www.linkedin.com/in/sanjeev-karthick/)
