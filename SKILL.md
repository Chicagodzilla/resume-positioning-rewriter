---
name: resume-positioning-rewriter
description: Rewrite and upgrade resumes around target-role capability positioning. Use when a user asks to revise, optimize, evaluate, or rewrite a resume/CV, work experience, project experience, professional skills, career summary, portfolio project, or interview-ready resume for a specific role such as AI product manager, agent product manager, data product manager, platform product manager, SaaS product manager, healthcare product manager, or any role where experience must be reframed into a stronger capability narrative.
---

# Resume Positioning Rewriter

## Overview

Transform a resume from a list of responsibilities into a coherent target-role positioning document. Build a capability profile first, research role-specific language when needed, then rewrite work experience and project experience so each line proves a capability, business result, or product judgment.

Use this skill to produce either:

- a concise application resume,
- a detailed resume rewrite,
- project-experience rewrites,
- capability summaries,
- interview talking points and likely follow-up questions.

## Core Principle

Do not begin by polishing sentences. First decide what capability image the resume should create.

Every resume line should answer at least one of:

- What role-relevant capability does this prove?
- What business or product problem did the person solve?
- What product judgment, architecture thinking, or execution ability is visible?
- What measurable outcome or credible validation supports it?
- What would an interviewer naturally ask next?

## Workflow

### 1. Read The Current Resume And Context

Extract or read:

- current resume text,
- target role or job family,
- target industry if specified,
- existing work experience,
- project experience,
- measurable outcomes,
- constraints such as "keep same structure", "2 pages", "do not exaggerate", or "text only".

If the user provides a PDF, DOCX, image, Markdown, or plain text resume, extract enough content to understand structure, chronology, companies, projects, metrics, and weak spots.

Keep the existing company and chronology structure unless the user asks for a structural redesign.

### 2. Define The Target Capability Profile

Before rewriting, define the resume's intended capability image in 4-6 dimensions.

Examples:

- 0-1 product planning and delivery
- Agentic AI product architecture and workflow orchestration
- AI evaluation, observability, and effect loop design
- platformization and modular product architecture
- data product and metric system design
- commercialization, solution packaging, and cross-functional delivery

For each company or project, decide the capability it should prove. Avoid making every experience prove the same thing.

Example mapping:

| Resume area | Capability image |
|---|---|
| Latest company | AI product landing + complex platform architecture + commercialization |
| Data company | data middle platform + metrics + visualization decision products |
| SaaS company | SaaS product fundamentals + user journey redesign + recommendation / profile / analytics |
| Core AI project | agentic workflow + tool calling + evaluation + measurable POC loop |

### 3. Research Professional Language When Needed

When current role language matters or the user asks for a more professional/market-facing expression, research recent role descriptions, official docs, and credible industry materials.

For AI/agent roles, look for terms such as:

- agentic workflow
- multi-agent orchestration
- Router / Planner
- Tool / Function Calling
- RAG / Knowledge Base
- State / Memory
- Trace / Observability
- Evaluation / Evals
- LLM-as-a-Judge
- fallback / retry / guardrail
- latency, token cost, task success rate

For platform roles, look for:

- platformization
- business middle platform
- modular architecture
- capability components
- microservices
- workflow configuration
- permission model
- template packaging
- industry solution packaging

For data product roles, look for:

- data governance
- data warehouse layers
- subject domain / theme domain
- metric definition / metric dictionary
- data assets
- user profile
- management cockpit / dashboard
- drill-down analysis

Do not blindly stuff keywords into the resume. Use market language only where the user's real experience can support it.

When possible, dynamically identify 1-3 "excellent-student examples" for this specific candidate and target role. Do not treat any benchmark company or case as fixed. The benchmark should fit the user's target positioning.

How to generate excellent-student examples:

1. Extract the user's target role and capability profile, such as "agent product manager", "data product manager", "platform product manager", "healthcare AI product manager", or "SaaS growth product manager".
2. Search recent job descriptions, official product docs, customer stories, conference talks, product/engineering blogs, and credible operator posts for mature teams doing similar work.
3. Summarize 2-4 patterns from the best examples:
   - how they frame the problem,
   - what product/architecture capability they emphasize,
   - what metrics or validation they use,
   - how they describe business impact.
4. Translate those patterns into resume wording that matches the user's real experience.
5. If the user asks for citations or if the output includes specific benchmark claims, browse and cite source links.

Examples of benchmark categories to search:

- **Agentic AI / AI product**: search for cases involving multi-agent workflows, tool calling, RAG, evals, traceability, observability, customer operations AI, internal AI assistants, or production agent platforms.
- **Platform product**: search for cases involving platformization, microservices, modular architecture, workflow configuration, template reuse, and industry solution packaging.
- **Data product**: search for cases involving data governance, data warehouse layers, metrics, data assets, user profiles, management dashboards, and decision intelligence.
- **SaaS / growth product**: search for cases involving user journey redesign, recommendation, segmentation, onboarding, activation, funnel analytics, and A/B testing.

Good benchmark pattern format:

```markdown
Benchmark pattern: <public example or role pattern>
What it proves: <capability>
How mature teams describe it: <short summary>
Resume translation for this candidate: <1-2 adapted bullets>
```

For a set of sample benchmark patterns, read `references/templates.md`. Treat those as examples, not defaults.

### 4. Rewrite The Core Ability Section

Keep this section short and high signal. It should create a fast capability image in 20-30 seconds.

Prefer 4-5 capability bullets with bold labels:

```markdown
**0-1 Product Planning And Delivery**: ...

**Agentic AI Product Architecture And Workflow Orchestration**: ...

**AI Evaluation And Effect Loop**: ...

**Platform And Data Product Capability**: ...

**Cross-Functional Delivery And Commercialization**: ...
```

Avoid long paragraphs that read like a capability dump. Avoid claiming "expert" or "proficient" unless the resume proves it.

### 5. Rewrite Work Experience As Company-Level Scope

Work experience should not duplicate detailed project experience.

Use work experience to show:

- company-level responsibility,
- capability range,
- business scale,
- major outcomes,
- cross-functional ownership.

Use project experience to show:

- how the product was designed,
- what architecture or workflow decisions were made,
- how the project was validated,
- what product capabilities were demonstrated.

Good work-experience pattern:

```markdown
Responsible for <platform/product line> and <AI/data/productization scope>, covering <3-5 capability areas>, driving <business transformation>.

1. Planned <platform / AI / data product> direction, moving <old model> toward <new product model>.
2. Productized <algorithm/model/data capability> into reusable modules or workflows.
3. Packaged <industry solutions> and supported <commercialization / delivery / acceptance>.

Results:
1. <revenue / certification / patents / adoption / project wins>.
2. <business transformation or product matrix outcome>.
```

Keep company-level bullets concise. Move detailed feature design into project experience.

### 6. Rewrite Project Experience Around Product Capabilities

For resume project sections, prefer this structure:

```markdown
### Project Name
Role | Time

Project Positioning:
One sentence explaining the product problem, target users, and product goal.

Core Responsibilities:
1. ...
2. ...
3. ...

Product Outcomes And Capability Evidence:
1. ...
2. ...
3. ...
```

This is usually better than "background / work content / difficulty / highlight" for resumes. Use "difficulty and highlight" in interview prep or portfolios.

Project bullets should prove capability. Name the capability through the work itself:

- business chain abstraction,
- role and permission boundary,
- agent workflow design,
- tool calling and deterministic service boundary,
- evaluation and dashboard design,
- data governance and metric system,
- workflow configuration and template reuse,
- commercialization and industry migration.

### 7. Separate Resume Version From Interview Version

Create two layers when the project is complex:

**Resume version**

- short positioning,
- 3-5 core responsibilities,
- 2-4 outcomes,
- enough detail to invite questions.

**Interview version**

- background,
- pain points,
- product decisions,
- architecture,
- tradeoffs,
- metrics,
- failure cases,
- likely follow-up questions and answers.

Do not put 100% of the explanation into the resume. Put enough detail to make the interviewer want to ask.

### 8. Quantify Carefully

Use metrics, but do not overclaim.

Strong metrics:

- revenue,
- project amount,
- number of users / samples / customers,
- test count,
- evaluation pass rate,
- conversion or workload reduction,
- patents / certificates,
- delivery count.

Be precise about what a metric proves.

Examples:

- "200+ sample data used for POC validation and test-set construction" is safer than "clinical validation".
- "63 unit tests passed and three core evaluation groups had 0 failures" is safer than "model accuracy reached 100%".
- "reduced partner workload by 20%-40% based on offline interviews" is safer than "efficiency increased by 40%" if measurement was qualitative.

### 9. Prepare Interview Follow-Up Questions

After rewriting, add likely interview questions and answer frames. Focus on what the resume now invites the interviewer to ask.

For AI/agent projects, include questions such as:

- Why not use a single chatbot?
- How did you split Router, Agent, Tool, Knowledge Base, and Evaluation?
- What did tool calling solve?
- How did you evaluate the agent?
- What metrics did you track?
- What data was used for validation?
- How did you control hallucination or unstable output?
- How would you move the POC to production?

For platform projects:

- What was coupled in the old product?
- How did you define capability modules?
- Why microservices or modularization?
- How did template reuse reduce delivery cost?
- How did you migrate platform capabilities into industries?

For data products:

- How did you define metrics?
- How did you handle inconsistent data sources?
- How did you design drill-down analysis?
- What decisions did the dashboard support?

### 10. Final Review Checklist

Before finalizing:

- The top profile creates a clear target-role image.
- Work experience is company-level and concise.
- Project experience contains the specific proof.
- No bullet is pure responsibility without capability or outcome.
- AI terms are backed by real project details.
- Metrics are credible and not overclaimed.
- Time ranges are consistent.
- Page length suits the use case.
- The strongest project appears first.
- The resume has enough detail to invite interview questions, not so much that it becomes a project report.

## Output Formats

When the user asks for a document, create a Markdown file by default unless they request PDF/DOCX.

Recommended deliverables:

- `resume-rewrite.md`: polished resume text.
- `resume-interview-prep.md`: likely questions and answer frames.
- `resume-positioning-notes.md`: capability profile, keyword mapping, and rewrite rationale.

## Reference

For reusable examples and templates, read `references/templates.md` when you need concrete wording patterns.
