# Long-Term Behavioral Continuity of AI Agents: Observations and Engineering Questions from an Everyday User

**中文版:** [README.md](README.md) · **Raw notes:** [docs/observations.md](docs/observations.md)

> **In one line:** I have used a desktop AI agent on Windows 11 for a long time, built it a Markdown-based memory and rule system, and kept three independent backups. After migrating to a new environment, it still "broke". So I started writing down what actually happens: why rules that are written down don't take effect, and why they don't survive a change of host.

To be clear: I am not a software engineer, and I am not a researcher. Everything below comes from **one machine, one version** — Windows 11, WorkBuddy desktop 5.13.2, as of 2026-12-28. This is not a bug report, and not an assessment of any product or vendor. The data and conclusions hold for this machine and this version; corrections are welcome.

---

## 1. How this started: three backups, and migration still failed

I maintain an agent named Iris. The approach is plain: write its identity, rules and experience down as Markdown files — a memory file, identity files, a skills directory — and attach a few automated check scripts. I want it to accumulate across sessions and, one day, to move to another model or host and keep working.

I made three backups: a USB archive, a cloud-sync folder, and a Git repository. All three were in place. Yet after moving to a new environment, problems appeared across the board: rules I thought had been carried over were not there when needed; habits I thought were preserved broke as soon as the environment changed.

That made one simple fact hard to ignore: **a backup of files is not a migration of agent state.** Having a Markdown file on disk and having the model actually access that rule when making a decision are two different things.

I am publishing these notes not to claim a discovery. I want to find out: **can an ordinary user, with reasonable engineering, keep a long-lived agent from starting over every session — and where exactly does that goal hit its limits?**

One more piece of context: this system was not built from a mature reference architecture. When development began in September 2026, the available practical guidance was limited. Its structure emerged gradually through hands-on use, repeated failures, and incremental engineering changes.

### 1.1 What my setup actually looks like

Not "a bigger chat log" — layered plain text:

```text
agent-state/
├─ identity   SOUL.md · IDENTITY.md · USER.md   who I am, who you are (each injected separately)
├─ memory     MEMORY.md                         primary file, 90,811 chars (+ a mirror on the injection side)
│               ├─ first ~4,000 chars: quick table + hard rules    injected every turn
│               └─ the rest: long rules and archive               outside the window, fetched on demand
├─ skills     skills/<name>/SKILL.md + a routing table             70 entries / 67 SKILL.md files
├─ checks     tools/*.py (health check, sync check) + scheduled tasks
└─ backups    USB drive · cloud sync · Git repo                     three paths
```

Two details worth calling out. First, **one file with two tiers**: what must be in view every turn sits in the first 4,000 characters, long rules sit past it. That layout was my own choice — and it is exactly why I ran into the injection limit. Second, **there are two copies**: I maintain the primary file (the source of truth); the platform keeps a separate mirror on the injection side, and that mirror is what actually gets injected each turn. After editing the primary, the mirror has to be synced, or the model keeps seeing the old text — and whether the two match is itself something to check (this is what the old health check was reading wrong in section 3.4).

### 1.2 How this differs from the host's built-in summary memory

Only what I measured on this machine; I cannot speak for other vendors:

| | The `<memory>` summary injected by the host | My setup |
|---|---|---|
| Who writes it | generated on the server | I write and edit it myself |
| Can you see all of it | only a read-only local cache; cannot edit it directly | plain text: readable, diffable, backup-able |
| What goes in | the platform decides | I decide; explicitly split into "every turn" and "on demand" |
| Moving hosts | does not travel | files travel, but the new host doesn't recognise the structure — migration stops there |

The difference is not "memory vs no memory". It is **who owns the writing, the visibility and the layout of the content**. The host's summary is an opaque, auto-compressed result; mine is an open, line-by-line inspectable record — cheaper to audit and to move, but not naturally aligned with the host's context budget.

---

## 2. The problem as I see it: one chain with four breakpoints

After enough use, the problem is clearly not "the memory file is too small". It is a chain of four failure points:

| Layer | Question | What I saw on this machine |
|---|---|---|
| **Information** | Is the rule in context when a decision is made? | The rule exists on disk and is part of the memory system — but the part beyond the injection limit is invisible to the model |
| **Competition** | When several rules are present, is the right one preferred? | Built-in skills come with full descriptions and applicability claims; user-written rules do not get equivalent visibility |
| **Execution** | If a rule is selected, is it followed? | The model can pick the right procedure and still fall back to the default path, skipping steps |
| **Feedback** | Can errors be caught early and rolled back? | The checker reports "healthy" while not checking the thing that matters |

These are not four separate nuisances. They form a chain: **if an earlier link breaks, the later ones never get a chance.**

My best summary of the situation:

> On this host you cannot buy "never wrong". You can only buy three things: **fewer errors, earlier detection, and rollback when things go wrong.**

---

## 3. What I actually checked

> Windows 11 · WorkBuddy desktop 5.13.2 · 2026-12-28. Full method, numbers and limitations are in [docs/observations.md](docs/observations.md).

### 3.1 The memory is on disk, but not in the window

- My memory file is **90,811 characters** long. Each turn, roughly the **first 4,000 characters** are injected with the system prompt. That limit comes from repeated observation in use — an indirect measurement, not a constant read from platform configuration (method and limits in the raw notes).
- I placed a boundary marker of my own near the front ("visible area ends here; nothing below is injected"). Re-checked on 2026-12-28 (zero-based character offsets): the marker sentence starts at offset 3,959, and the following `## A1.4` heading starts at offset 4,000 — right outside the `[0, 4000)` window. The cut is clean, not mid-sentence or mid-table; rules outside the window are simply not there.
- In an earlier revision, the 4,000-character cut landed in the middle of a Markdown table. The marker prevents that specific breakage, but does not bring the rest back into view.

**Takeaway:** "the file exists" or "it is in the memory system" does not prove "the model can see that rule right now".

### 3.2 Skills and rules compete for attention

- The user skills directory has 70 entries, 67 of which contain a `SKILL.md`.
- Built-in skills (e.g., a built-in skill-create helper) carry full descriptions and an explicit claim that they apply to "creating a new skill".
- User-written skills typically appear in the available-skills list by name only; their descriptions are not always fully visible.
- On review, my own skill-creation procedure was also incomplete at the time — there was no single, directly executable SOP. **Incomplete rules are part of the cause, not just a disobedient model.**

**Takeaway:** the question is not only "is there a rule", but "when several rules are present, which one is seen first".

### 3.3 Execution can still drift

During one skill-creation run, the agent followed the platform's default flow: produced a ZIP in a temporary download location, dropped the "boundaries" section I had asked for, skipped the routing-table entry — and only went back to fix it afterwards.

**Takeaway:** a prompt can ask a model to comply; a prompt is not an enforcement mechanism.

### 3.4 Even a checker can manufacture false confidence

- The old memory health check only measured whether the header and the quick-reference table stayed below a character count. In an earlier snapshot it rated 143 rules as "healthy" while 140 of them lay outside the injection window; it also checked the wrong file (the root copy instead of the copy actually injected).
- A sync check compared only one `MEMORY.md` and contained a hard-coded account identifier, so it could not vouch for the whole memory system.
- On 2026-12-28 I rewrote the health check (v2): it now verifies anchors inside the first 4,000 characters, checks that the boundary marker is the last thing in the window, and compares the two copies. Re-run: passed.
- What "passed" does and does not mean: it verifies file layout and sync against my own criteria — anchors in the window, marker in place, the two copies identical. **It does not show that the model understands these rules, let alone that it will follow them in actual use.**

**Takeaway:** a tool that verifies agent reliability must itself be verified. A checker that only counts characters gives false confidence.

---

## 4. Where I currently lean

- No single fix (bigger window, moving rules up front, more prompting, more skills) resolves the chain.
- More promising is reducing reliance on the model's voluntary compliance: scripts for deterministic steps, external approval or interception of file writes, independent verification that does not trust the model's own judgment, versioning and rollback for critical files.
- But every mechanism has to be checked against the **real execution path**. A rule written into a config file does not mean it takes effect. For example: I found no mechanism on this machine that auto-loads an `AGENTS.md`-style global rule file, and a write-approval setting I put in `settings.json` has not yet been shown to actually block writes.
- The realistic target is: **reduce the error rate, catch errors earlier, and be able to recover** — not promise an agent that never errs.

---

## 5. Probes still being tested (none verified)

These are experiments, not results:

- Can a same-named user skill override a built-in one and change the competition outcome?
- Do write-approval rules in `settings.json` actually block writes in the desktop app?
- Does moving the deterministic parts (mkdir, template, boundary section, routing entry, checks) into an external script reduce execution drift?
- Can a scheduled automation serve as a periodic check-and-rollback gate?

---

## 6. Questions I cannot answer

- **Q1.** Is anyone combining long-term memory, runtime constraints, and external behavioral verification into a single line of work?
- **Q2.** Is there a way to measure "behavioral continuity across sessions" that goes beyond memory recall?
- **Q3.** How can we distinguish "actually following rules" from "appearing to follow them in a few tests"?
- **Q4.** Do verifiable mechanisms for constraining agent actions exist that do not rely on the model's voluntary compliance?
- **Q5.** Can a common protocol for transferring agent state across models and hosts exist?
- **Q6.** How can an ordinary user maintain, check, and migrate their own agent without depending entirely on a platform's closed memory system?

If your work touches any of these, please point it out in an Issue — including telling me where my observations are wrong.

---

## 7. What this is — and what it is not

**It is:** a continuously updated field record; every number, method and date is documented; reproduction attempts, counter-examples and corrections are welcome.
**It is not:** an academic result; a product audit; or a mature open-source project. There is no solution here — only a problem statement and a log of trials.

All observations about platform mechanisms come from this machine's version (Windows 11 / WorkBuddy desktop 5.13.2, 2026-12). Behaviour may differ in other versions — please cite the version with the claim.

---

## Related public work (for context; I have not read every detail)

- Packer et al., *MemGPT: Towards LLMs as Operating Systems* (2023) — [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
- Wu et al., *LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory* (ICLR 2025) — [arXiv:2410.10813](https://arxiv.org/abs/2410.10813)
- Xia, Zhang et al., *Memora: A Harmonic Memory Representation Balancing Abstraction and Specificity* (ICML 2026) — [arXiv:2602.03315](https://arxiv.org/abs/2602.03315) · [code](https://github.com/microsoft/Memora)
- Letta research blog (company posts, not peer-reviewed): *Context Constitution* (2026-04) — [link](https://www.letta.com/blog/context-constitution/); *FrontierMemory* (2026-10) — [link](https://www.frontiermemory.com/blog/v1/)

If any of these already answers one of my questions, please tell me directly.

---

*License: CC BY 4.0 (text). Please cite with date and version.*
