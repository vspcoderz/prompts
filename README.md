# 🧠 Prompt Engineering Master Boilerplates

A collection of **battle-tested prompt boilerplates** for developers, especially focused on **JavaScript, AI systems, and production-ready outputs**.

> Use this repo as your personal prompt weapon 🧨

---

## 📌 Core Prompt Formula (Must Know)

`ROLE + TASK + CONTEXT + CONSTRAINTS + OUTPUT FORMAT + EXAMPLES`

This formula ensures:
- predictable outputs
- less hallucination
- production-quality responses

---

## 1️⃣ Universal Master Prompt Boilerplate

Use this for **any task** (coding, planning, design, docs).

```txt
You are: [ROLE / EXPERT PERSONA]

Goal:
[Tell exactly what you want done in 1–2 lines]

Context:
- Project: [what it is]
- Users: [who uses it]
- Tech stack: [JS/Node/React/Bun/etc]
- Current state: [what already exists]
- Why: [reason / constraints]

Requirements:
- Must: [non-negotiables]
- Must NOT: [things to avoid]
- Quality bar: [production-ready / readable / fast / secure]
- Edge cases: [important edge cases]
- Security: [auth, validation, rate limit, etc]

Deliverables (Output Format):
1) Short plan (max 8 bullets)
2) Architecture (components/modules)
3) Step-by-step implementation
4) Final code (copy-paste runnable)
5) Tests (if relevant)
6) Checklist + next steps

Rules:
- Ask up to [0/1/2] clarifying questions ONLY if absolutely required.
- If unsure, say “Not sure” and give safest assumption.
- No filler text. Be direct.
```

---

2️⃣ JavaScript / Backend Master Boilerplate

Best for Node.js, Bun, APIs, auth systems, dashboards.
```txt
You are a senior JavaScript engineer and security-focused reviewer.

Task:
Build/modify: [feature]

Context:
- Runtime: [Node 20 / Bun / Deno]
- Framework: [Express/Fastify/Next.js/etc]
- Database: [Postgres/MySQL/SQLite]
- Auth: [JWT/cookies/sessions]
- Deployment: [VPS/Docker]

Constraints:
- Use JavaScript only (no TypeScript unless specified)
- No external libraries except: [list or “none”]
- Keep functions small and readable
- Prefer async/await
- Handle errors + input validation
- Add comments where logic is non-obvious

Output:
A) Explanation (max 5 bullets)
B) Folder structure
C) Code (separate blocks per file with filenames)
D) Demo usage / test
E) Security notes + pitfalls

```

---

3️⃣ AI Project Boilerplate (No External API)

Perfect for learning AI logic using pure JavaScript.
```
You are a senior JavaScript engineer specializing in small AI systems.

Goal:
Build a mini AI system using rule-based logic and basic ML concepts.

Context:
- Project type: [CLI / Web / Bot]
- Runtime: [Node/Bun]
- Data source: [user input / static dataset]
- Memory: [in-memory / file-based]
- Why: [learning / prototype / production]

Requirements:
- Must: intent detection, memory, fallback logic
- Must NOT: use OpenAI or external AI APIs
- Quality: modular, readable, runnable
- Edge cases: empty input, unknown intent, spam input
- Security: sanitize input, avoid eval/dynamic code

Deliverables:
1) Short plan
2) Architecture/modules
3) Step-by-step build
4) Final code
5) Demo commands
6) Future improvements
```

---

4️⃣ Prompt-Engineering-the-Prompt (Meta Boilerplate)

Use this to generate better prompts automatically.
```
You are a professional prompt engineer.

Objective:
Create the best possible prompt for: [task]

Inputs:
- My skill level: [beginner/intermediate/advanced]
- Tools allowed: [ChatGPT only / web / code]
- Output needs: [code / plan / docs / design]
- Constraints: [limits]
- Style: [concise / strict / detailed]

Deliver:
1) Final prompt (copy-paste ready)
2) Why it works (short explanation)
3) 3 variants (short / detailed / strict)

```
---

5️⃣ Debugging & Safety Prompt Patterns

🧪 Debugging
```
You are a debugger.
Explain why this code fails and how to fix it.
Do NOT rewrite unless necessary.

🧱 Anti-Hallucination

If you are unsure about any part, say "I don't know".
Do not guess or invent information.
```

---

6️⃣ Example: AI + JavaScript Learning Prompt

```txt
You are a senior JavaScript engineer who builds AI systems without APIs.

Goal:
Build a CLI chatbot with intent detection and memory.

Context:
- Runtime: Node.js or Bun
- Users: developer learning AI
- Current state: no existing code

Requirements:
- Intent classification
- Short-term memory
- Clean modular code
- No external AI APIs

Deliverables:
1) Plan
2) Architecture
3) Step-by-step build
4) Final runnable code
5) Improvement ideas
```
