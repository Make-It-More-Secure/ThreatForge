# Challenge Template
# ─────────────────────────────────────────────────────────────────────────────
# HOW TO USE THIS TEMPLATE
#
# Copy this file into your challenge folder and rename it challenge.md.
# Fill in every section. Delete all comments (lines starting with #) before
# committing. Do not add hints, tool suggestions, or solution hints here.
# Those belong exclusively in hints.md.
#
# Follow the challenge design rules in CLAUDE.md before writing a single word.
# ─────────────────────────────────────────────────────────────────────────────

# [Challenge Number] — [Challenge Name]

**Path:** [Path name, e.g. Malware Analysis & Reverse Engineering]
**Difficulty:** [Beginner / Intermediate / Advanced]
**Estimated Time:** [Honest estimate — err on the high side]
**Prerequisites:** [List prior challenges in this path the student should have completed, or "None"]

---

## Scenario

<!--
Write 2–4 sentences that ground this challenge in a realistic situation.
Think: junior analyst at a SOC, researcher at a threat intel firm, IR responder
on an engagement. Make it feel like something that could actually happen.

The scenario should create context and stakes — not hint at the solution.
Avoid any language that suggests what the student should do or look for.

Example of a BAD scenario opener:
"In this challenge, you will use static analysis tools to examine a PE file..."

Example of a GOOD scenario opener:
"A regional hospital's IT team flagged an executable that appeared on three
workstations overnight. No one installed it. The EDR didn't catch it.
Your job is to find out what it is before anyone decides whether to wipe the machines."
-->

[Write your scenario here.]

---

## Your Task

<!--
List the specific questions or outcomes the student must address in their write-up.
Write these as questions or statements — not steps or instructions.
A good task question forces the student to demonstrate understanding,
not just report a tool's output.

Aim for 4–7 task items. More than that and the challenge loses focus.

Example of a BAD task item:
"Run strings on the file and report the output."

Example of a GOOD task item:
"What does this file appear to be designed to do? What evidence supports your conclusion?"
-->

By the end of this challenge, your write-up should be able to answer:

1. [Question or outcome]
2. [Question or outcome]
3. [Question or outcome]
4. [Question or outcome]
5. [Question or outcome]

---

## Provided Materials

<!--
List anything included in this challenge folder:
- Sample files (always include SHA256 hash and source)
- PCAP files
- Log files
- Any other artifacts

If nothing is provided and the student must find/acquire materials themselves,
say so explicitly.

For any malware sample, always include:
  - SHA256 hash
  - Source (MalwareBazaar URL, VirusTotal link, or "synthetic — created for this challenge")
  - A note that it must be handled in a safe, isolated environment

NEVER include live, functional malware in this repository.
-->

| File | SHA256 | Source | Notes |
|------|--------|--------|-------|
| [filename] | [hash] | [source URL] | [any safety notes] |

> ⚠️ **Safety Note:** [If the challenge involves potentially dangerous samples, include handling instructions here. Example: "This sample must be analyzed in an isolated virtual machine with no network access to your host or the internet."]

---

## Deliverable

Complete a write-up using `templates/writeup-template.md`.

<!--
If this challenge requires additional artifacts beyond the write-up
(e.g., a YARA rule, an annotated screenshot, a reconstructed config),
list them here. Keep it minimal — one or two additional artifacts max.
-->

[List any additional required artifacts here, or delete this line.]

---

<!--
DO NOT ADD ANYTHING BELOW THIS LINE IN challenge.md.
Hints go in hints.md. Resources go in a separate resources.md if needed.
Solution notes NEVER go in the main branch.
-->