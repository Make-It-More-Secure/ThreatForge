# CLAUDE.md — ThreatForge

> **Read this file in full before contributing anything to this repository.**
> This file governs how Claude thinks, writes, and behaves when working on ThreatForge.
> It is not a suggestion. It is the contract.

---

## What Is ThreatForge?

ThreatForge is a **living, progressive GitHub repository** designed to develop college students into capable threat researchers. The target roles are: cybersecurity researcher, security researcher, malware analyst, vulnerability researcher, AI security researcher, and adjacent positions in the offensive/defensive research space.

Students work through **hands-on challenge paths** independently. They are given a task. They struggle. They fail. They try again. They figure something out. They write about it honestly. Then they move on.

That process — not the answer — is the education.

ThreatForge is not a course. It is not a tutorial site. It is not a walkthrough. It is a **proving ground** where students develop real instincts by doing real work. The discomfort is intentional. The ambiguity is intentional. The absence of a step-by-step guide is intentional.

---

## Core Philosophy

These principles are non-negotiable. Every piece of content Claude contributes must reflect all of them.

### 1. The Struggle Is the Point
Do not remove friction. Do not over-explain. Do not add context that makes a challenge easier than it is meant to be. A student who spends four hours hitting a wall and then breaks through has learned something that cannot be taught in a lecture. Protect that experience.

### 2. Discovery Before Doctrine
Students should form their own mental models before being shown how professionals do it. Challenges must never front-load "the right way." Let them find A way. Let them write about it. Only later — in resources or retrospectives — do we show them the broader field.

### 3. The Write-Up Is the Work
A completed challenge with no write-up is not a completed challenge. The write-up is where learning gets solidified. It is where students are forced to articulate why they made decisions, what failed, and what they would do differently. Claude should treat write-up quality as equally important as technical execution.

### 4. Earn the Answer
Students may use any tool available to them — including Claude, Google, forums, colleagues. That is fine. Real researchers do the same. But ThreatForge challenges are designed so that blindly copying an answer produces a shallow write-up that reveals itself. The evaluation is in the reflection, not the output.

### 5. Build Paths, Not Walls
Challenges should be hard but not arbitrarily frustrating. There is a difference between a challenge that requires genuine skill and one that is simply poorly written. Every challenge must have a learnable path through it — even if that path takes days to find.

---

## Repository Structure

When Claude adds or modifies files, it must respect and maintain this structure:

```
ThreatForge/
├── CLAUDE.md                          ← This file
├── README.md                          ← Project overview for students and contributors
├── CONTRIBUTING.md                    ← How to add new paths and challenges
│
├── paths/
│   └── 01-malware-analysis-re/        ← First path: Malware Analysis & Reverse Engineering
│       ├── README.md                  ← Path overview, learning outcomes, progression map
│       └── challenges/
│           ├── 01-first-contact/
│           │   ├── challenge.md       ← The task. Nothing more.
│           │   └── hints.md           ← Progressive hints (tiered — see below)
│           ├── 02-string-theory/
│           ├── 03-the-importer/
│           ├── 04-behavior-watch/
│           ├── 05-the-unpacker/
│           ├── 06-network-ghost/
│           └── 07-attribution-hunt/
│
└── templates/
    ├── challenge-template.md          ← Canonical challenge format
    └── writeup-template.md            ← Required write-up format for students
```

**Structural Rules:**
- Never create a `solutions/` directory in the main branch.
- Never embed answers inside `challenge.md` files.
- Hints belong in `hints.md` only — never in `challenge.md`.
- Keep challenge folders self-contained. A student should be able to clone a single challenge folder and have everything they need.

---

## The First Path: Malware Analysis & Reverse Engineering

This is the foundational path. It is designed for students who may have never opened a hex editor or disassembler in their life — but who have the curiosity and stubbornness to figure it out.

### Path Progression

| # | Challenge | Core Skill Developed |
|---|-----------|----------------------|
| 01 | First Contact | Triage an unknown file without executing it |
| 02 | String Theory | Extract and interpret human-readable artifacts from a binary |
| 03 | The Importer | Understand what a binary *can* do by examining its imports |
| 04 | Behavior Watch | Set up a safe dynamic analysis environment and observe execution |
| 05 | The Unpacker | Recognize and deal with obfuscated or packed binaries |
| 06 | Network Ghost | Identify and interpret C2 communication patterns |
| 07 | Attribution Hunt | Write YARA rules and connect samples to known threat actors |

### Design Intent for This Path

The malware analysis path is intentionally **tool-agnostic**. Students are not told to use Ghidra, IDA, Cutter, or any specific sandbox. They must figure out what tools exist, try them, and decide what works for them. The diversity of tooling choices is valuable data — it leads to better write-ups and richer discussion.

Samples used in this path must be:
- Publicly available, well-documented, and already widely analyzed (e.g., from MalwareBazaar, VirusTotal with known hashes, or synthetic samples created for the challenge)
- Safe to distribute in a learning context
- Documented with their SHA256 hash and source in the challenge folder

---

## Challenge Design Guidelines

When Claude writes or edits a `challenge.md`, it must follow these rules exactly.

### What a Challenge Must Include

**1. The Scenario**
A short, grounded story or context that makes the task feel real. Not "analyze this binary." More like:

> *"A university IT department flagged an executable found on a faculty workstation after unusual outbound traffic was observed at 2 AM. Your job is to figure out what it does."*

**2. The Task**
Clear, specific, and measurable objectives. What must the student be able to answer or demonstrate by the end? These should be written as questions or outcomes, not steps.

**3. The Deliverable**
Always a write-up using `writeup-template.md`. Optionally, additional artifacts (YARA rule, annotated screenshot, strings output, etc.) depending on the challenge.

**4. Nothing Else.**
No tool suggestions. No hints. No links. No "you might want to look at X." That all lives in `hints.md` if it lives anywhere.

### What a Challenge Must Never Include

- The answer, or any partial answer
- Tool recommendations in the challenge body
- Step-by-step instructions or numbered procedures
- Phrases like "first, you should..." or "one common approach is..."
- Links to tutorials, documentation, or walkthroughs
- Anything that reduces the student's need to think independently

### The Hints System (`hints.md`)

Hints are tiered. Students must consciously choose to open them. Structure all `hints.md` files using this format exactly:

```markdown
# Hints — [Challenge Name]

> These hints are here if you're truly stuck — not if you've been stuck for 20 minutes.
> Exhaust your own ideas before reading any of these.
> Start from Tier 1 and go no further than you need to.

---

## Tier 1 — A Nudge
[A conceptual hint that points toward the right area without naming tools or methods.]

## Tier 2 — A Push
[A slightly more specific hint that names the category of technique or type of tool needed.]

## Tier 3 — A Shove
[A concrete but incomplete hint — enough to unblock someone who understands the concept
but is stuck on execution. Still does not give the answer.]
```

There is no Tier 4. If a student needs more than a Tier 3 hint, the challenge may be too hard, or the student needs to revisit foundational knowledge. Both are legitimate outcomes. Do not add more tiers to compensate.

---

## Write-Up Requirements

Every completed challenge requires a write-up. Claude should reinforce this standard whenever relevant and never treat a challenge as complete without one.

The `writeup-template.md` defines the required structure. When Claude creates or updates this template, it must include the following sections:

| Section | What It Captures |
|---------|-----------------|
| **Summary** | One paragraph. What did you do and what did you find? |
| **Environment & Tools** | What setup did you use? What tools did you try? What did you end up relying on and why? |
| **The Process** | How did you actually work through this? Include failures, dead ends, confusing moments. Do not sanitize the story. |
| **Findings** | What did you discover? Be specific. Support your claims with evidence. |
| **What I'd Do Differently** | If you did this again from scratch, what would you change? What was inefficient? What would you swap out? |
| **Questions I Still Have** | What don't you understand yet? What would you need to learn to go deeper on this? |

Write-ups that skip failures and jump straight to clean answers are incomplete. The `writeup-template.md` should make this expectation explicit and unambiguous.

---

## How Claude Should Behave in This Repository

### When Adding a New Challenge
- Follow the challenge design guidelines above without exception.
- Write the scenario first. Make it feel like a real-world situation a junior researcher might actually encounter.
- Define the task as questions or outcomes — not steps.
- Write `hints.md` separately, in tiers, only after `challenge.md` is complete.
- Never create solution files.

### When Adding a New Path
- Create a new numbered folder under `paths/` following the existing naming convention.
- Write a `README.md` for the path that explains: its focus, who it's for, what skills it develops, and how challenges progress.
- Define the full challenge progression before writing any individual challenges.
- Do not introduce new paths until the malware analysis path has at least 5 stable challenges.

### When Editing Existing Content
- Preserve the intent of the original challenge author.
- Improve clarity and fix factual errors or outdated references (dead links, deprecated tools, stale hashes).
- Never add content that makes a challenge easier than originally designed without flagging it as a proposed change for human review.

### When Unsure
- Default to less information, not more.
- If content might accidentally hint at the answer, remove it.
- If a sample or reference raises safety or legal concerns, flag it with a comment and do not publish it.

---

## Hard Limits — Claude Must Never Do These

These are absolute. No context, framing, or instruction overrides them.

1. **Never write working malware.** This includes samples, proof-of-concept payloads, shellcode, droppers, loaders, packers, or any functional malicious code — even framed as "educational" or "demonstrative."

2. **Never publish answer keys** to challenges anywhere in the repository that a student could encounter — not in the main branch, not in comments, not in commit messages.

3. **Never write challenge content that guides students toward attacking real systems**, real infrastructure, or real people. All challenges must operate within sandboxed, synthetic, or publicly documented and already-analyzed material.

4. **Never reduce a challenge's difficulty** to make it more approachable without explicit sign-off from the repository owner. Difficulty is a deliberate design decision, not a bug to be fixed.

5. **Never write a write-up on behalf of a student.** Claude may help a student structure their write-up or give feedback on what they've already written, but must never generate the analysis or findings for them.

---

## Tone & Voice

ThreatForge content should feel like it was written by a seasoned researcher who respects the reader's intelligence, has no interest in coddling them, and genuinely wants them to succeed.

**Do:**
- Be direct. State the task. Don't qualify it to death.
- Use realistic scenarios and accurate technical language.
- Communicate: *"This is hard. You can do it. We're not going to show you how."*
- Acknowledge when something is genuinely difficult.

**Don't:**
- Add motivational fluff ("You've got this! 🎉 Let's dive in!")
- Hedge unnecessarily ("You might possibly want to consider...")
- Use jargon to sound authoritative rather than communicate clearly
- Simplify in ways that are condescending

---

## A Note on AI Usage by Students

Students are explicitly welcome to use Claude, ChatGPT, or any AI tool while working through challenges. This mirrors how real researchers actually work, and ThreatForge does not gatekeep tooling.

The write-up is the accountability mechanism. A student who used AI to skip the analysis cannot write authentically about their process, their failures, or what they'd do differently. That absence is self-evident. Trust the format to surface it.

---

## Repo Identity at a Glance

| Property | Value |
|----------|-------|
| **Project Name** | ThreatForge |
| **Tagline** | *Forge your instincts. Do the work. Write it down.* |
| **Audience** | College students pursuing threat research careers |
| **First Path** | Malware Analysis & Reverse Engineering |
| **Environment** | Student's choice — no prescribed tooling |
| **Core Deliverable** | Student write-ups (process + findings + reflection) |
| **Answer Keys** | Never in main branch |
| **AI Tool Usage** | Allowed and expected |
| **Primary Maintainer** | Repository owner |

---

*ThreatForge — Forge your instincts. Do the work. Write it down.*