---
layout: section
permalink: /research/
title: research
description: Agentic Software Engineering — research on specifying, generating, verifying and governing AI agents safely.
eyebrow: Research agenda
heading: Agentic Software Engineering
lead: "The discipline of developing, verifying, deploying and governing software in which AI agents act autonomously, covering both agents that build software and software built around agents."
nav: true
nav_order: 1
---

<section>
<div class="home-wrap">
<div class="home-narrow">
<h2>Why it matters</h2>
<p class="home-body" style="margin-top: 16px">When AI agents act beyond their intended boundaries, whether in a codebase, a customer conversation or a clinical workflow, a routine task can become a crisis: deleted production data, broken services, and financial losses for businesses and their customers.</p>
<p class="home-body" style="margin-top: 16px">By <b>safe</b>, we mean agents that stay within their boundaries, produce verifiable work, resist attack, and remain under human oversight. Our research gives engineering teams the methods and tools to get there, across four stages: specify, generate, verify and govern.</p>
</div>
</div>
</section>

<section class="home-alt">
<div class="home-wrap home-stack">

<div class="home-stage">
<div class="home-stage-head">
<div class="home-pillar-stage">01 · Specify</div>
<h3>Does the agent know what we want?</h3>
<p>Agents are only as good as the intent they are given. We turn requirements into precise specifications and acceptance tests that agents can act on, from multi-modal requirements to domain documents.</p>
</div>
<div class="home-stage-papers">
<div class="home-paper"><span class="home-paper-venue">SANER 2027</span><span class="home-paper-title">Requirements as Oracle: Agentic Exploration over Simulated Software for Acceptance Test Generation</span></div>
<div class="home-paper"><span class="home-paper-venue">ASE 2026</span><span class="home-paper-title">Requirements-Augmented Generation for Trustworthy Acceptance Testing of LLM-Based Software</span></div>
<div class="home-paper"><span class="home-paper-venue">ASE 2025</span><span class="home-paper-title">Multi-Modal Requirements Data-based Acceptance Criteria Generation using LLMs</span></div>
<div class="home-paper"><span class="home-paper-venue">RE 2025</span><span class="home-paper-title">From Domain Documents to Requirements: AI-Powered Retrieval-Augmented Generation in the Space Industry</span></div>
<div class="home-paper"><span class="home-paper-venue">TOSEM 2026</span><span class="home-paper-title">Requirements-Driven Automated Software Testing: A Systematic Review</span></div>
</div>
</div>

<div class="home-stage">
<div class="home-stage-head">
<div class="home-pillar-stage">02 · Generate</div>
<h3>Can agents build what we asked for?</h3>
<p>Coding agents and code chat write, explain and refine software. We study how well they do it with the right context, in production at Atlassian, and where people stay in control.</p>
</div>
<div class="home-stage-papers">
<div class="home-paper"><span class="home-paper-venue">ICSE-SEIP 2027</span><span class="home-paper-title">Ask Me Anything: Towards Designing an Effective Code Chat Agent with Heterogeneous Information Sources</span></div>
<div class="home-paper"><span class="home-paper-venue">ICSE 2025</span><span class="home-paper-title">Human-In-the-Loop Software Development Agents</span></div>
<div class="home-paper"><span class="home-paper-venue">ICSME 2025</span><span class="home-paper-title">Code Readability in the Age of Large Language Models: An Industrial Case Study from Atlassian</span></div>
<div class="home-paper"><span class="home-paper-venue">TOSEM 2026</span><span class="home-paper-title">Pitfalls in language models for code intelligence: A taxonomy and survey</span></div>
<div class="home-paper"><span class="home-paper-venue">JSS 2025</span><span class="home-paper-title">Enhancing large language models for text-to-testcase generation</span></div>
<div class="home-paper"><span class="home-paper-venue">TOSEM 2024</span><span class="home-paper-title">Refining ChatGPT-generated code: Characterizing and mitigating code quality issues</span></div>
<div class="home-paper"><span class="home-paper-venue">IST 2024</span><span class="home-paper-title">Syntax-aware on-the-fly code completion</span></div>
</div>
</div>

<div class="home-stage">
<div class="home-stage-head">
<div class="home-pillar-stage">03 · Verify</div>
<h3>Can we trust what agents produce?</h3>
<p>Agents now write and review code. We check their work against intent, catch hallucinated feedback, find and repair vulnerabilities, and measure what agents actually do. This work runs in production with Atlassian.</p>
</div>
<div class="home-stage-papers">
<div class="home-paper"><span class="home-paper-venue">ICSE-SEIP 2026</span><span class="home-paper-title">RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation at Atlassian</span></div>
<div class="home-paper"><span class="home-paper-venue">FSE 2026</span><span class="home-paper-title">HalluJudge: A Reference-Free Hallucination Detection for Context Misalignment in Code Review Automation</span></div>
<div class="home-paper"><span class="home-paper-venue">ASE 2026</span><span class="home-paper-title">AgenticSCR: An Autonomous Agentic Secure Code Review for Immature Vulnerabilities Detection</span></div>
<div class="home-paper"><span class="home-paper-venue">ASE 2026</span><span class="home-paper-title">Agentic Code Review in the Terminal: A Trajectory-Level Analysis of Behavior, Cost, and Human-Alignment</span></div>
<div class="home-paper"><span class="home-paper-venue">TSE 2027</span><span class="home-paper-title">AgenticRepair: Multi-Faceted Program Context Engineering for Agentic Vulnerability Repair</span></div>
<div class="home-paper"><span class="home-paper-venue">APSEC 2026</span><span class="home-paper-title">AgenticVulHunter: Bringing Local Agentic Vulnerability Hunting to Your Terminal</span></div>
<div class="home-paper"><span class="home-paper-venue">ICSME 2026</span><span class="home-paper-title">CodeChat-Eval: Evaluating LLMs in Multi-Turn Code Refinement Dialogues</span></div>
<div class="home-paper"><span class="home-paper-venue">TSE 2026</span><span class="home-paper-title">MORTAR: Multi-Turn Metamorphic Testing for LLM-based Dialogue Systems</span></div>
</div>
</div>

<div class="home-stage">
<div class="home-stage-head">
<div class="home-pillar-stage">04 · Govern</div>
<h3>Is it safe to run, and who is accountable?</h3>
<p>Governance only works when it can be enforced. We build runtime guardrails and security tooling that keep agents within their boundaries, study how practitioners handle ethics, fairness and risk, and turn governance principles into controls that can be measured and audited.</p>
<p style="margin-top: 12px">Supported by the Monash AI Institute (agentic AI governance, with Prof Amy Shi-Nash) and the CSIRO Next Generation Graduates program (RAISE: Responsible AI Software Engineering).</p>
</div>
<div class="home-stage-papers">
<div class="home-paper"><span class="home-paper-venue">ASE 2025</span><span class="home-paper-title">AdaptiveGuard: Towards Adaptive Runtime Safety for LLM-Powered Software</span></div>
<div class="home-paper"><span class="home-paper-venue">APSEC 2026</span><span class="home-paper-title">DecipherGuard: Safeguarding Enterprise Agentic Chatbots from Obfuscation-based Jailbreak Attacks</span></div>
<div class="home-paper"><span class="home-paper-venue">AIware 2025</span><span class="home-paper-title">SEALGuard: Safeguarding the Multilingual Conversations in Southeast Asian Languages for AI-Powered Software</span></div>
<div class="home-paper"><span class="home-paper-venue">ICSE 2026</span><span class="home-paper-title">When AI Takes the Wheel: Security Analysis of Framework-Constrained Program Generation</span></div>
<div class="home-paper"><span class="home-paper-venue">SANER 2025</span><span class="home-paper-title">Protect Your Secrets: Understanding and Measuring Data Exposure in VSCode Extensions</span></div>
<div class="home-paper"><span class="home-paper-venue">TOSEM 2025</span><span class="home-paper-title">AI for DevSecOps: A landscape and future opportunities</span></div>
<div class="home-paper"><span class="home-paper-venue">IEEE Software 2025</span><span class="home-paper-title">MLOps, LLMOps, FMOps, and Beyond</span></div>
<div class="home-paper"><span class="home-paper-venue">EMSE 2025</span><span class="home-paper-title">Navigating Fairness: Practitioners' Understanding, Challenges, and Strategies in AI/ML Development</span></div>
<div class="home-paper"><span class="home-paper-venue">TOSEM 2024</span><span class="home-paper-title">Ethics in the Age of AI: An Analysis of AI Practitioners' Awareness and Challenges</span></div>
</div>
</div>

</div>
</section>

<section>
<div class="home-wrap home-stack">
<div class="home-narrow">
<h2>Foundations</h2>
<p class="home-body" style="margin-top: 16px">This agenda builds on more than a decade of our research on trustworthy AI for software engineering. That work set practical guidelines for building and explaining AI models of software, and was recognised with an ACM SIGSOFT Distinguished Paper Award (ASE 2021) and a SANER 2025 Most Influential Paper Award.</p>
</div>
<div class="home-steps">
<div class="home-card home-card-lg"><div class="home-card-tag">Step 1</div><h3>Explainable AI for software engineering</h3><p class="home-card-text">Defect prediction that is practical, explainable and actionable, with an open online book that has reached readers in more than 80 countries. <a href="https://xai4se.github.io">xai4se.github.io</a></p></div>
<div class="home-card home-card-lg"><div class="home-card-tag">Step 2</div><h3>AI for software security</h3><p class="home-card-text">Detecting, explaining and repairing vulnerabilities at line level, inside the developer's IDE. <a href="https://marketplace.visualstudio.com/items?itemName=AIBugHunter.aibughunter">AIBugHunter</a> has 1,000+ installs.</p></div>
<div class="home-card home-card-lg"><div class="home-card-tag">Step 3</div><h3>Responsible and safe LLM software</h3><p class="home-card-text">LLM-based code review and test generation with industry partners, and safeguards for LLM-powered software.</p></div>
<div class="home-card home-card-lg" style="background: var(--home-navy); color: #FFFFFF; border-color: var(--home-navy)"><div class="home-card-tag" style="color: #8FA6FF">Now</div><h3 style="color: #FFFFFF">Agentic software engineering</h3><p class="home-card-text" style="color: #C3CBDB">Agents that build software, and software built around agents: specified, generated, verified and governed safely.</p></div>
</div>
</div>
</section>

<section class="home-alt">
<div class="home-wrap home-stack-sm">
<div class="home-narrow">
<h2>Beyond software</h2>
<p class="home-body" style="margin-top: 16px">The same methods make agents safe wherever they are deployed.</p>
</div>
<div class="home-grid-4">
<div class="home-card"><div class="home-card-title">Enterprise assistants</div><div class="home-card-text">Safeguarding agentic chatbots and virtual assistants against jailbreaks and misuse.</div></div>
<div class="home-card"><div class="home-card-title">Healthcare</div><div class="home-card-text">Emergency department wait-time prediction, in use at several Australian hospitals. <a href="https://www.annemergmed.com/article/S0196-0644(21)00121-9/fulltext">Annals of Emergency Medicine</a></div></div>
<div class="home-card"><div class="home-card-title">Space industry</div><div class="home-card-text">AI-powered retrieval that turns domain documents into requirements (RE 2025).</div></div>
<div class="home-card"><div class="home-card-title">Multilingual communities</div><div class="home-card-text">Safeguards for AI conversations in Southeast Asian languages.</div></div>
</div>
</div>
</section>

<section>
<div class="home-wrap">
<div class="home-cta-band">
<div><h3>Deploying agents in your field?</h3><p>We collaborate with industry partners and with researchers in health, finance, law and government.</p></div>
<a class="home-btn home-btn-light" href="mailto:chakkrit@monash.edu">Get in touch</a>
</div>
</div>
</section>
