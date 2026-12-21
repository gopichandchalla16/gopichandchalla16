<img src="assets/gopichand-header.svg" width="100%" alt="Gopichand Challa | AI agents, evaluations and Python">

<p align="center">
  <a href="https://gopichand-exe.pages.dev/"><strong>Portfolio</strong></a> ·
  <a href="https://gopichand-exe.pages.dev/resume/">Resume</a> ·
  <a href="https://www.linkedin.com/in/gopichandchalla">LinkedIn</a> ·
  <a href="mailto:gopichandchalla516@gmail.com">Email</a> ·
  <a href="https://dev.to/gopichand_dev">Writing</a> ·
  <a href="https://x.com/GopichandAI">X</a>
</p>

I build and test AI agents in Python. One question I keep coming back to is what an agent should do when a tool fails or returns the wrong data.

**Available immediately** for junior AI or Python engineering roles and paid internships. Based in Guntur, India. Open to Chennai, Bengaluru and remote work.

## Proof of work, with links you can check

| Claim | Where to verify it |
|---|---|
| I write tests for agent behaviour | [response-call-check](https://github.com/gopichandchalla16/response-call-check): offline checker for recorded function calls, standard library only, 19 passing tests |
| I fix real failures in my own projects | [StockSense AI fix](https://github.com/gopichandchalla16/StockSense-AI/pull/1) (retries were not bounded when both model providers failed) and [AI-Sentinel fix](https://github.com/gopichandchalla16/AI-Sentinel/pull/1) (a missing transaction was labelled safe). Both merged |
| I add tests and CI to hackathon code | [NovaAI Nexus](https://github.com/gopichandchalla16/novaai-nexus-honeypot): 22 pytest tests and a GitHub Actions workflow, added after the hackathon |
| I write down what my projects cannot do | A Known Limitations section in the README of [StockSense AI](https://github.com/gopichandchalla16/StockSense-AI), [AI-Sentinel](https://github.com/gopichandchalla16/AI-Sentinel), [NovaAI Nexus](https://github.com/gopichandchalla16/novaai-nexus-honeypot) and [the audit environment](https://github.com/gopichandchalla16/smart-contract-audit-env) |
| I work in a team | [Infosys Springboard project](https://github.com/gopichandchalla16/infosys-internship-real-time-industry-insight-system): a team of four, 100 of the 141 commits are mine |
| I keep shipping | [100 Days of Solana](https://github.com/gopichandchalla16/100-days-of-solana): 78 of 100 days logged in public |

## What I can do on your team

- **Test agents.** Check that an agent called the right tool with the right arguments, before a prompt change ships.
- **Make LLM features fail safely.** Add retries with a limit, a fallback provider and an offline mode, so an outage does not crash the product.
- **Build small Python services.** FastAPI endpoints with typed inputs and outputs, API key auth and deployment on Render or Vercel.
- **Say what is not done.** Every project of mine lists what it does not handle yet.

## Start with the code

### [response-call-check](https://github.com/gopichandchalla16/response-call-check) · Maintainer

A support agent looks up the wrong order and then tries to cancel it. Would a test catch both mistakes? I built a small command-line tool to check recorded OpenAI Responses API calls without replaying actions or spending API credits.

[Try the example](https://github.com/gopichandchalla16/response-call-check#try-it-in-a-minute) · [Read the tests](https://github.com/gopichandchalla16/response-call-check/blob/main/test_callcheck.py) · [See the decimal precision fix](https://github.com/gopichandchalla16/response-call-check/commit/d92eb8290ed81e3c29be7982675e55ff1c071018)

### [EvalWatch · Precision@K](https://github.com/noora-ekramy/evalwatch/pull/9) · External pull request

I proposed a retrieval scorer for a problem recall alone can miss. If a search returns both relevant documents and three irrelevant ones, recall@5 is 100% but precision@5 is only 40%. [Review the implementation and tests](https://github.com/noora-ekramy/evalwatch/pull/9/files).

## Fixes merged in my repositories

**[StockSense AI](https://github.com/gopichandchalla16/StockSense-AI)** · Team project using LangGraph and Streamlit. When both model providers returned HTTP 503, the backup called itself. [Limiting retries](https://github.com/gopichandchalla16/StockSense-AI/pull/1) lets the offline summary run.

**[AI-Sentinel](https://github.com/gopichandchalla16/AI-Sentinel)** · A missing Solana transaction could be labelled safe. [The fix](https://github.com/gopichandchalla16/AI-Sentinel/pull/1) checks the signature and returns an error if the record can't be verified.

Both fixes were tested with simulated provider responses.

## Other work

### [OpenEnv · Smart contract audit environment](https://github.com/gopichandchalla16/smart-contract-audit-env)

I built a reinforcement learning environment for reviewing Solidity contracts and fine-tuned Qwen2.5-1.5B with GRPO and QLoRA. Training reward rose from **0.030 at step 10 to 0.329 at step 200**. That measures training progress. Accuracy on unseen contracts is a separate question.

[Model on Hugging Face](https://huggingface.co/Gopichand0516/smart-contract-audit-qwen-grpo)

### [Project Samarth](https://github.com/gopichandchalla16/Project_Samarth_Prototype)

Python tools query Indian crop and weather datasets. Gemini turns the results into a brief and is asked to cite the dataset behind each claim. [Try the app](https://samarth-data-insights.streamlit.app/)

## Where my projects stop

These are hackathon, internship and learning projects. I do not claim users, scale or accuracy numbers I have not measured. For example, NovaAI Nexus detects scams with rules, not a trained model, and the audit environment's training reward says nothing yet about unseen contracts. Each README says so, in the Known Limitations section, so you can judge the work for what it is.

## Experience and tools

I worked on retrieval and chatbots at **Innomatics Research Labs** and built a market intelligence dashboard with three teammates at **Infosys Springboard**. My Solana work includes Turbin3, Solana Fall School and [100 Days of Solana](https://github.com/gopichandchalla16/100-days-of-solana).

`Python` `FastAPI` `LangGraph` `SQL` `Docker` `TypeScript` `Solana RPC` `Rust` `Anchor`

<details>
<summary>Writing and credentials</summary>

- [CPI on Solana: The Mental Model I Wish I Had on Day 71](https://dev.to/gopichand_dev/cpi-on-solana-the-mental-model-i-wish-i-had-on-day-71-ceh)
- [What I Learned About PDAs in a Week of Building on Solana](https://dev.to/gopichand_dev/what-i-learned-about-pdas-in-a-week-of-building-on-solana-4n9b)

Oracle Cloud Infrastructure Generative AI Professional (2025) · Meta Data Analyst Professional Certificate (2024)

</details>
