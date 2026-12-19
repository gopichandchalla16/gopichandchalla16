<img src="assets/gopichand-header.svg" width="100%" alt="Gopichand Challa | Applied AI and Solana engineering">

<p align="center">
  <a href="https://gopichand-exe.pages.dev/"><strong>Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/gopichandchalla">LinkedIn</a> ·
  <a href="mailto:gopichandchalla516@gmail.com">Email</a> ·
  <a href="https://dev.to/gopichand_dev">Writing</a> ·
  <a href="https://x.com/GopichandAI">X</a>
</p>

I build Python services, AI agents and Solana tools. I like working out what an app should do when the data it needs is missing.

In a market briefing, an offline summary can still help. In a transaction scanner, a missing record means there's no basis for a safety verdict.

**Open to junior engineering roles and paid internships.** Based in Guntur, India. Available immediately for Chennai, Bengaluru or remote work.

## Two fixes you can review

| Project | What went wrong | Evidence |
| --- | --- | --- |
| [AI-Sentinel](https://github.com/gopichandchalla16/AI-Sentinel) | The scanner could label an unknown Solana transaction safe. The patch checks the signature and returns an error when it can't verify the record. | [2/11 → 11/11 passing](https://github.com/gopichandchalla16/AI-Sentinel/pull/1) |
| [StockSense AI](https://github.com/gopichandchalla16/StockSense-AI) | When both model endpoints returned HTTP 503, the backup called itself. The patch limits the backup to one attempt so the offline brief can run. | [3 fallback tests](https://github.com/gopichandchalla16/StockSense-AI/pull/1) |

Both patches were tested with simulated provider responses. The links go to the pull requests in my own repositories.

## Selected projects

### [OpenEnv · Smart contract audit environment](https://github.com/gopichandchalla16/smart-contract-audit-env)

I built a reinforcement learning environment for reviewing Solidity contracts and fine-tuned Qwen2.5-1.5B with GRPO and QLoRA. Training reward rose from **0.030 at step 10 to 0.329 at step 200**. That measures training progress. Accuracy on unseen contracts is a separate question.

[Model on Hugging Face](https://huggingface.co/Gopichand0516/smart-contract-audit-qwen-grpo)

### [Project Samarth](https://github.com/gopichandchalla16/Project_Samarth_Prototype)

Python tools query Indian crop and weather datasets. Gemini turns the results into a brief and is asked to cite the dataset behind each claim. [Try the app](https://samarth-data-insights.streamlit.app/)

### [StockSense AI](https://github.com/gopichandchalla16/StockSense-AI)

I used LangGraph to bring price patterns, news sentiment and portfolio questions into a single Streamlit dashboard. [Try the dashboard](https://stocksense-neuralforge.streamlit.app/)

## Experience and tools

I worked on retrieval and chatbots at **Innomatics Research Labs** and built a market intelligence dashboard with three teammates at **Infosys Springboard**. My Solana work includes Turbin3, Solana Fall School and [100 Days of Solana](https://github.com/gopichandchalla16/100-days-of-solana).

`Python` `FastAPI` `LangGraph` `SQL` `Docker` `TypeScript` `Solana RPC` `Rust` `Anchor`

<details>
<summary>Writing and credentials</summary>

- [CPI on Solana: The Mental Model I Wish I Had on Day 71](https://dev.to/gopichand_dev/cpi-on-solana-the-mental-model-i-wish-i-had-on-day-71-ceh)
- [What I Learned About PDAs in a Week of Building on Solana](https://dev.to/gopichand_dev/what-i-learned-about-pdas-in-a-week-of-building-on-solana-4n9b)

Oracle Cloud Infrastructure Generative AI Professional (2025) · Meta Data Analyst Professional Certificate (2024)

</details>
