# Resume Positioning Rewriter Templates

Use this reference when you need concrete wording patterns, capability maps, and benchmark examples.

## 1. Capability Profile Template

```markdown
## Core Capabilities

**0-1 Product Planning And Delivery**: <from research / scenario definition / requirements to delivery and commercialization>.

**Agentic AI Product Architecture And Workflow Orchestration**: <business workflow modeling, Router / Planner, multi-agent orchestration, tool calling, RAG / knowledge base, state / memory, prompt strategy>.

**AI Evaluation And Effect Loop**: <task success, tool-call correctness, answer accuracy, latency, token cost, fallback, business adoption, trace / eval / test-set loop>.

**Platform And Data Product Capability**: <platformization, modular abstraction, permissions, data governance, metrics, dashboard, user profiles>.

**Cross-Functional Delivery And Commercialization**: <engineering / algorithm / design / sales / delivery coordination, solution packaging, project wins>.
```

## 2. Company Work Experience Template

Use company work experience as a summary of scope and outcomes, not as the place for every project detail.

```markdown
Responsible for <platform/product line> and <AI/data/productization scope>, covering <3-5 capability areas>, driving <business transformation>.

1. Planned <platform / AI / data product> direction, moving <old delivery model> toward <new product model>.
2. Productized <algorithm/model/data/workflow capability> into reusable modules, tools, or workflows.
3. Packaged <industry solutions> and supported <commercialization / delivery / acceptance>.

Results:
1. <Revenue / adoption / project wins / certification / patents>.
2. <Business transformation or product matrix outcome>.
```

## 3. Project Experience Template

```markdown
### <Project Name>
<Role> | <Time>

Project Positioning:
<One sentence describing target users, core problem, and product goal.>

Core Responsibilities:
1. <Business chain / workflow abstraction>.
2. <Product architecture / capability modules / agent workflow>.
3. <Tool, data, evaluation, permission, or platform mechanism>.
4. <Commercialization, delivery, or cross-functional execution if relevant>.

Product Outcomes And Capability Evidence:
1. <POC / launch / delivery result>.
2. <Metric / validation / revenue / adoption>.
3. <Capability proven by the project>.
```

## 4. Excellent-Student Benchmark Examples

These are not fixed defaults and not resume text to copy. They show how mature teams frame similar capabilities in public materials. For each user, search for benchmark examples that match that person's target role, industry, and experience, then paraphrase the pattern and adapt it to the user's real work.

### 4.1 Evaluation-Driven Enterprise AI: Morgan Stanley

Public source: OpenAI customer story, "Morgan Stanley uses AI evals to shape the future of financial services"  
Reference URL: https://openai.com/index/morgan-stanley/

What the public case emphasizes:

- AI was embedded into advisor workflows, not described as a standalone chatbot.
- Evaluation was treated as a foundation for adoption, not a later QA step.
- Experts and prompt engineers graded accuracy and coherence.
- Regression suites and sample questions supported compliance and reliability.
- Adoption and business use were quantified.

Resume pattern to learn:

```markdown
Designed an eval-driven AI workflow for <business users>, using expert feedback, regression samples, and output-quality criteria to improve reliability before scaling; tracked adoption and workflow impact rather than only model-generation quality.
```

When to use this pattern:

- AI assistant, knowledge retrieval, summarization, high-trust domains, financial/medical/legal/compliance-sensitive scenarios.

### 4.2 Multi-Agent Orchestration And Observability: ServiceNow

Public source: LangChain customer story, "How ServiceNow uses LangSmith to get visibility into its customer success agents"  
Reference URL: https://www.langchain.com/blog/customers-servicenow

What the public case emphasizes:

- Multiple specialized agents coordinate across a full customer lifecycle.
- Fragmented agents needed a unified orchestration layer.
- The architecture uses supervisor-style orchestration and specialized subagents.
- Observability records inputs, outputs, context, latency, and token counts at each step.
- Custom metrics and LLM-as-judge evaluators assess agent-specific tasks.

Resume pattern to learn:

```markdown
Designed a multi-agent workflow spanning <business lifecycle>, splitting supervisor orchestration and specialized agents, with traceability across routing, tool calls, latency, token cost, and task-specific evaluation metrics.
```

When to use this pattern:

- Customer success, sales operations, care management, workflow automation, multi-role enterprise systems.

### 4.3 Modular Agent Platform And Tool Abstraction: Madrigal Pharmaceuticals

Public source: LangChain customer story, "How Madrigal Built a Flexible and Scalable Multi-Agent Research and Intelligence Platform for Pharma"  
Reference URL: https://www.langchain.com/blog/customers-madrigal

What the public case emphasizes:

- A single use case became a reusable multi-agent platform.
- Data sources were normalized into consistent tool interfaces.
- Capabilities were built as swappable skills rather than hardcoded workflows.
- Observability connected prototype behavior to production issues.
- Production failures fed back into eval datasets.

Resume pattern to learn:

```markdown
Abstracted heterogeneous data sources into consistent tool interfaces and modular capabilities, enabling new use cases to reuse the same agentic workflow; built trace/eval feedback loops so real failures became test cases for continuous improvement.
```

When to use this pattern:

- Data-heavy AI platforms, healthcare/pharma research, enterprise knowledge systems, cross-domain agent workflows.

### 4.4 Customer-Service AI At Scale: Klarna

Public source: Klarna press release, "AI assistant handles two-thirds of customer service chats in its first month"  
Reference URL: https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/

What the public case emphasizes:

- AI is described by business workload handled, not just technology used.
- Results include volume, resolution speed, language coverage, and operational impact.
- The assistant handles end-to-end customer-service interactions.

Resume pattern to learn:

```markdown
Built an AI workflow for <service scenario>, covering <end-to-end tasks>, and evaluated success through workload coverage, resolution time, repeat-contact reduction, and operational cost impact.
```

When to use this pattern:

- Customer support automation, operations assistants, service workflow AI, call-center or chat assistant products.

## 5. Capability-To-Wording Cheat Sheet

| Capability to prove | Strong wording |
|---|---|
| Strong product fundamentals | from 0-1 scenario definition, requirement decomposition, product architecture, PRD/prototype, delivery and acceptance |
| Agent architecture | Router / Planner, multi-agent orchestration, tool calling, RAG, state/memory, evaluation and analytics |
| Platform thinking | platform base, capability components, modular abstraction, configurable workflows, template reuse |
| Data product | data governance, subject domain, metric definition, data assets, user profile, management dashboard |
| Algorithm productization | package model/algorithm capability into configurable, reusable product modules |
| Evaluation mindset | task success rate, tool-call correctness, structured output completeness, source coverage, latency, token cost |
| Commercialization | industry solution packaging, demo, white paper, presales materials, customer wins, revenue |

## 6. Interview Follow-Up Template

For each project, prepare:

```markdown
Likely Question:
<What the interviewer may ask based on this bullet.>

Answer Frame:
1. Context: <why this mattered>.
2. Decision: <what product decision you made>.
3. Design: <how architecture/workflow/data/metrics worked>.
4. Result: <what changed or how it was validated>.
5. Reflection: <what you would improve next>.
```

Example:

```markdown
Likely Question:
Why did you design multiple agents instead of one chatbot?

Answer Frame:
Different user roles and tasks had different risk levels, data needs, and tool permissions. I separated routing, policy, domain agents, tools, and evaluation so retrieval, interpretation, calculation, and follow-up tasks could be controlled and measured independently. This reduced tool misuse and made the POC easier to evaluate through route accuracy, tool-call correctness, structured-output completeness, and adoption metrics.
```
