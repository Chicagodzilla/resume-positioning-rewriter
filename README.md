# Resume Positioning Rewriter

Most resumes do not fail because the candidate has no experience.

They fail because the experience does not prove a clear capability.

**Resume Positioning Rewriter** is a Codex Skill that rewrites resumes around target-role positioning. It turns scattered responsibilities into a sharp capability narrative, maps real experience to role-relevant strengths, and prepares the candidate to defend every strong claim in an interview.

It does not make a resume sound prettier.

It makes a resume harder to ignore.

## Repository Description

Resume Positioning Rewriter is a Codex Skill for capability-driven resume rewriting. It builds a target-role capability profile, maps real experience to role-relevant strengths, rewrites skills/work/projects with stronger positioning, and prepares likely interview questions and answer frames.

## The Problem

A weak resume usually has one of these problems:

- It says what the candidate did, but not what capability it proves.
- It lists projects, but does not show product judgment.
- It uses generic wording that could describe anyone.
- It repeats the same story in work experience and project experience.
- It claims strong skills, but gives no evidence.
- It shows outcomes, but does not connect them to the candidate's decisions.
- It sounds polished, but collapses when an interviewer asks follow-up questions.

This skill is built for the painful middle ground: candidates who have real experience, but whose resumes do not yet make that experience obvious.

## The Core Idea

Before rewriting sentences, define the capability profile.

```text
target role
  -> capability profile
  -> role language and benchmark research
  -> experience-to-capability mapping
  -> resume rewrite
  -> interview defense
```

The resume should not merely record a career.

It should make a hiring team understand, quickly and confidently:

> This person can do the job.

## What This Skill Does

### 1. Builds A Target-Role Capability Profile

The skill first identifies what the resume must prove.

Examples:

- 0-1 product planning and delivery
- platform and modular architecture design
- data product and metric system design
- AI workflow and agentic product design
- evaluation, observability, and effect-loop thinking
- commercialization and cross-functional delivery

The goal is to create a resume with a recognizable professional shape, not a pile of unrelated achievements.

### 2. Maps Every Experience To A Purpose

Each company and project should do a different job.

Work experience should summarize scope, ownership, and business results.

Project experience should prove how the candidate thinks, designs, validates, and delivers.

This prevents the most common resume problem: saying the same thing twice, once under work experience and again under projects.

### 3. Searches For Professional Language And Benchmark Patterns

The skill can research target-role language and public benchmark examples instead of guessing.

It looks for how mature teams describe similar work:

- What problem do they emphasize?
- What architecture or product capability do they name?
- What metrics do they track?
- How do they connect the work to business impact?

Then it adapts those patterns to the candidate's real experience.

It does not copy public case studies.

It learns the language of strong examples.

### 4. Rewrites Work Experience At The Right Level

Work experience should answer:

- What did this person own at company level?
- What business or product transformation did they drive?
- What scale or outcome did they reach?

Good work experience is concise.

It should make the reader want to look at the projects for proof.

### 5. Rewrites Project Experience As Evidence

Project experience should answer:

- What was the product problem?
- What did the candidate design?
- What tradeoff or architecture decision mattered?
- What metric, launch, validation, or business result proves it worked?

Recommended structure:

```markdown
### Project Name
Role | Time

Project Positioning:
One sentence describing the users, problem, and product goal.

Core Responsibilities:
1. Business chain or workflow abstraction.
2. Product architecture or capability module design.
3. Data, tool, evaluation, permission, or platform mechanism.
4. Commercialization, delivery, or cross-functional execution if relevant.

Product Outcomes And Capability Evidence:
1. POC, launch, delivery, or adoption result.
2. Metric, validation, revenue, or scale.
3. Capability proven by the project.
```

This is stronger than a long "background / work content / difficulties / highlights" section.

The resume gives the interviewer the signal.

The interview gives the candidate room to explain the story.

## What Makes It Different

### It Optimizes For Positioning, Not Decoration

Many resume tools polish wording.

This skill asks what the resume is supposed to prove.

### It Uses Real Experience Only

The skill should not invent metrics, inflate responsibility, or claim technical depth the candidate cannot defend.

Strong positioning is not exaggeration.

It is accurate emphasis.

### It Builds Interview Defense Into The Resume

Every strong bullet should survive a follow-up question.

The skill prepares likely interview questions and answer frames based on the rewritten resume.

If a line sounds impressive but cannot be explained, it should be rewritten or removed.

## Typical Outputs

The skill can produce:

- a concise application resume,
- a detailed resume rewrite,
- a stronger core capability section,
- rewritten work experience,
- rewritten project experience,
- role-specific resume versions,
- interview questions and answer frames,
- positioning notes explaining why each section was written that way.

## Example

### Before

```markdown
Responsible for AI product design and platform upgrade. Designed agent workflows, knowledge base, and dashboard. Promoted industry solutions.
```

### After

```markdown
Responsible for platform upgrade and AI product landing, covering platformization, agentic workflow exploration, algorithm productization, edge-AI packaging, and industry solution commercialization.

1. Planned the platformization and microservice upgrade of <Product>, moving a project-delivery tool toward a "platform base + capability components + industry applications" product system.
2. Designed agentic workflows for <business scenario>, including task decomposition, multi-agent orchestration, knowledge/SOP assets, evaluation metrics, and demo loops.
3. Packaged algorithm capabilities into configurable and reusable product modules, supporting industry solution delivery and customer expansion.
```

The second version does not just sound better.

It tells the reader what kind of product person this is.

## Dynamic Benchmarking

Good resumes borrow the logic of strong industry examples, not their wording.

For each target role, the skill can search for public examples such as:

- official customer stories,
- product and engineering blogs,
- conference talks,
- job descriptions,
- operator posts,
- credible company case studies.

It then extracts reusable patterns:

```markdown
Benchmark pattern: <public example or role pattern>
What it proves: <capability>
How mature teams describe it: <problem, architecture, metrics, impact>
Resume translation: <adapted bullet based on the candidate's real experience>
```

This makes the resume sound current without becoming a keyword dump.

## Interview Preparation

A resume is only useful if the candidate can defend it.

This skill prepares likely follow-up questions such as:

- Why did you choose this product architecture?
- What was the old workflow and what changed?
- How did you define success metrics?
- What was your role versus the engineering or algorithm team?
- How did you validate the product?
- What would you improve in the next version?
- Which claim in this project would you remove if challenged?

The goal is not to memorize answers.

The goal is to know the story behind every strong line.

## Best Used With

Provide:

- the current resume,
- the target role or job description,
- page-length constraints,
- real metrics and outcomes,
- projects worth highlighting,
- any claims that must stay conservative.

The better the raw truth, the sharper the rewrite.

## Guardrails

This skill should avoid:

- inventing metrics,
- exaggerating ownership,
- claiming tools or frameworks the candidate cannot explain,
- copying benchmark examples,
- hiding weak evidence behind buzzwords,
- turning the resume into a project report.

A good resume is not the longest possible version of a career.

It is the clearest version of the candidate's fit.

## Files

```text
resume-positioning-rewriter/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── templates.md
```

## Suggested Prompt

```text
Use $resume-positioning-rewriter to rewrite my resume for a target role. Build a capability profile first, research role-specific language and benchmark patterns, then rewrite my skills, work experience, project experience, and likely interview answers.
```
