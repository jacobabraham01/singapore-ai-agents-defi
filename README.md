# Autonomous AI Agents in Singapore's Decentralized Financial Ecosystem

**An interactive case-study zine on AI agents, crypto trading and accountability in Singapore.**

By **Jacob Abraham** · Informatics, Indiana University Bloomington (Luddy School of Informatics, Computing, and Engineering)

**[View the live zine →](https://jacobabraham01.github.io/singapore-ai-agents-defi/)**

![Cover of the zine: an animated 3D particle globe beside the title](preview.png)

## The question

An AI can move a customer's crypto in seconds. Who gets to decide when it should stop?

The zine follows a hypothetical Singapore fintech firm whose AI treasury agent proposes swaps on Ethereum and Solana. It asks whether the lead architect should let the agent trade customers' digital assets on its own within set limits, or require human approval for higher-risk transactions, even if that costs speed.

## What's inside

| # | Chapter | Focus |
|---|---------|-------|
| 01 | The system | How an AI proposal becomes a signed, final swap on Ethereum or Solana |
| 02 | The decision | The architect's dilemma during a flash crash, framed by the ACM Code of Ethics |
| 03 | The stakeholders | Wallet owners, the lead architect, the deploying firm, liquidity providers and Singapore authorities |
| 04 | Two ethical lenses | Utilitarian and duty-based readings of the approval tradeoff |
| 05 | Singapore governance | MAS Project Guardian, the Payment Services Act, IMDA's agentic AI framework and MAS AI risk guidelines |
| 06 | The recommendations | An interactive allow / hold / block test of three proposed trades, plus a 6-month and 1–3 year roadmap |
| 07 | How my case took shape | How the research question evolved across the case-study papers |
| 08 | Case study prep | The full stakeholder analysis, ethical analysis and recommendations papers |
| 09 | Sources | Full bibliography |
| 10 | About me | Author background and links |

## Recommendations

1. **Explain permissions first.** Customers see what the agent can trade, their limits, and when a person steps in.
2. **Check every trade independently before signing.** A policy checker outside the model blocks anything beyond the customer's limits, and signing keys stay out of the model's direct control.
3. **Stress-test before deployment.** Simulate flash crashes, stale data and repeated trades, then track approval delays and blocked attempts.
4. **Separate trading funds from main holdings.** The agent works only with a designated wallet sized to what the customer approved.

## Features

- Ten scroll-driven chapters with a chapter progress bar and previous / next controls
- Real-time 3D particle scenes built with Three.js, including a Marina Bay skyline
- An interactive trade simulator that sorts proposed trades into allow, hold or block
- A "Pause motion" control and support for the reduced-motion system setting
- In-text citations linked to primary sources
- One self-contained HTML file with no server or build step

## Built with

React · Three.js (React Three Fiber) · TypeScript · CSS

## Run it locally

Download `index.html` and open it in any modern browser. WebGL is needed for the 3D scenes.

## Sources

Key references include the Monetary Authority of Singapore (MAS), the Infocomm Media Development Authority (IMDA), Singapore's Payment Services Act 2019, the ACM Code of Ethics, the Stanford Encyclopedia of Philosophy, and Ethereum, Solana and Uniswap documentation. The full list is in the zine's Sources chapter.

## Note

The firm and AI agent in this case are hypothetical. This is an academic case study, not financial or legal advice.

## Contact

- LinkedIn: [linkedin.com/in/jacobabraham01](https://www.linkedin.com/in/jacobabraham01)
- Email: jacobabraham057@gmail.com

© 2026 Jacob Abraham. All rights reserved.
