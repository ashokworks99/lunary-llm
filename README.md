<h1 align="center">Lunary Llm - LLM Prompt Tracing and Monitoring for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Lunary Llm, prompt tracing, LLM observability, usage monitoring, response evaluation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Lunary Llm on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://ashokworks99.github.io/lunary-llm/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer who has spent two years building and shipping LLM features for a small B2B SaaS team. They picked up Lunary Llm about eight months ago and now use it for tracing prompts, tracking token usage across staging and production, and spot-checking model quality after deployments.

## Opening question

> Q: What does a normal day with Lunary Llm look like for you?

Most mornings start in the trace view. The engineer filters to the last 24 hours, scans latency outliers, and opens one or two slow requests to read the full prompt and response pair. If a deploy happened the night before, they compare error rates between indexed versions of the same chain to see whether the new prompt actually helped.

## On the workflow

> Q: How do you get a new project or prompt chain set up in Lunary Llm?

Create the project, grab the API key, and point the SDK at your endpoint. The engineer prefers running the tracers with a tag for each environment, so staging traffic never mixes with production in the trace list. Tags take a minute to add and save an entire confused afternoon later.

> Q: What are you looking at in the middle of a working session?

The trace explorer, mostly the per-step call list for a single request. The engineer expands nested calls, checks token counts at each step, and toggles the diff between two runs to find where a prompt change shifted the output. That diff view is the panel they never close during debugging.
​
> Q: How do you wrap up and hand something off?

Before a release, the engineer opens the evaluation view, runs a saved dataset through the latest prompt version, and exports the scores as CSV for the product lead. The trace permalink goes into the pull request, so anyone reviewing can see the exact request that justified the prompt change.

## Hot takes

| Topic | Hot take |
|---|---|
| Auto-tracing | worth enabling from day one |
| Tags | best kept simple and one per environment |
| Datasets | small and real beats large and synthetic |
| Playground | overrated once you have prod traces |
| Prompt versions | worth learning early |

## Closing question

> Q: What would you tell someone starting with Lunary Llm today?

Set up your environment tags before shipping anything, and decide the naming convention then. The engineer says the first week is the only cheap time to do it. Later, when staging and production are tangled in one trace list, fixing the tags means touching every call site in the codebase.

## Notes
​
Lunary is an open-source project by its respective maintainers. Windows is a platform used to access the software and SDKs. Model names and provider APIs referenced belong to their respective owners. This page is an unaffiliated write-up.

<!-- m:a800fc7ab3 -->

