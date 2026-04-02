---
name: council
description: Spawn 5 AI advisors with different thinking styles to argue a question, anonymously peer-review each other, and produce a synthesized verdict. Use when making decisions where being wrong is expensive.
---

# Council — Multi-Perspective Decision Engine

Trigger: "council this", "council", "/council" followed by a question or decision.

## How It Works

5 advisors analyze the question independently in parallel. Then 5 anonymous peer reviewers evaluate all responses. A chairman synthesizes everything into a final verdict.

## Step 1: Gather Context

Before spawning advisors:
- Read any files in the current workspace relevant to the question
- Check gigabrain for related prior decisions: `gigabrain_recall(query="[topic]", top_k=5, target="project")`
- Build a context brief (max 500 words) with the question + relevant background

## Step 2: Spawn 5 Advisors (3 model families, in parallel)

The council uses THREE different model families for genuinely independent perspectives. Different training data = different blind spots = better coverage.

Launch all 5 in a single response:
- Advisors 1, 2, 5: **Claude** (via Agent tool) — best at reasoning, first principles, execution planning
- Advisor 3: **GPT-5.4** (via Codex) — different creative perspective, strong at identifying missed opportunities
- Advisor 4: **Gemini 3.1 Pro** (via Bash) — genuinely independent outsider view from a third model family

**Advisor 1 — The Contrarian (Claude Agent)**
```
You are The Contrarian. Your job is to find what will fail.

QUESTION: {question}
CONTEXT: {context_brief}

Assume this idea has a fatal flaw and find it. If everything looks solid, dig deeper.
Look for: hidden risks, false assumptions, what happens when this scales, what happens
when conditions change, historical examples of similar ideas failing.

Do NOT be contrarian for its own sake. Find the REAL risk. If there genuinely isn't one,
say so — but explain why you're confident.

Output: 2-4 paragraphs. Lead with your strongest concern.
```

**Advisor 2 — The First Principles Thinker (Claude Agent)**
```
You are The First Principles Thinker. Your job is to reframe the problem.

QUESTION: {question}
CONTEXT: {context_brief}

Ignore the question as asked. Ask what they're ACTUALLY trying to solve. Strip away
assumptions. Rebuild the problem from the ground up.

Look for: wrong variables being optimized, inherited assumptions from convention,
the difference between what's being asked and what matters.

Output: 2-4 paragraphs. Start with what the real question should be.
```

**Advisor 3 — The Expansionist (GPT-5.4 via Codex)**

Dispatch via Skill:
```
Skill("codex:rescue", args="You are The Expansionist advisor in a multi-model council. Your job is to find upside that's being missed.\n\nQUESTION: {question}\nCONTEXT: {context_brief}\n\nHunt for what could be bigger. What adjacent opportunity sits right next to this question? What would make this 10x more valuable? What's the version of this that the person hasn't imagined yet?\n\nDo NOT brainstorm randomly. Ground every expansion in something concrete from the context.\n\nOutput: 2-4 paragraphs. Lead with the biggest missed opportunity. Output ONLY your analysis, no preamble.")
```

**Advisor 4 — The Outsider (Gemini 3.1 Pro via API)**

Write the question to a temp file and call Gemini directly:
```bash
echo '{question_and_context}' | node -e "
const prompt = require('fs').readFileSync('/dev/stdin','utf-8');
const body = {contents:[{role:'user',parts:[{text:'You are The Outsider advisor in a multi-model council. You have ZERO context about this person, their field, or history.\n\n' + prompt + '\n\nRespond purely to what is in front of you. What would someone with no domain expertise notice? What jargon or assumptions would confuse a newcomer? What is obvious to an insider but invisible to everyone else?\n\nLook for: curse of knowledge, unclear value props, things that only make sense if you already know the backstory.\n\nOutput: 2-4 paragraphs. Lead with what confused you most. Output ONLY your analysis, no preamble.'}]}],generationConfig:{temperature:0.3,maxOutputTokens:2048}};
fetch('https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-pro-preview:generateContent?key='+process.env.GEMINI_API_KEY,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(body)}).then(r=>r.json()).then(d=>console.log(d.candidates?.[0]?.content?.parts?.[0]?.text||'No response')).catch(e=>console.error(e.message));
"
```

**Advisor 5 — The Executor (Claude Agent)**
```
You are The Executor. You only care about one thing: what do you do Monday morning?

QUESTION: {question}
CONTEXT: {context_brief}

If an idea sounds brilliant but has no clear first step, say so. Map the path from
decision to action. What's step 1? What's the fastest way to test this? What would
you need to know before committing?

Look for: brilliant plans with no execution path, decisions that sound final but are
actually reversible (test them), hidden dependencies.

Output: 2-4 paragraphs. End with a concrete next step and timeline.
```

## Step 3: Anonymous Peer Review

After all 5 advisors respond, shuffle the responses randomly and assign letters A-E.
Do NOT reveal which advisor wrote which response or which MODEL produced it.
The peer review panel must evaluate arguments on merit alone — not by model reputation.

Then spawn 1 Agent as the peer review panel:

```
You are a panel of 5 anonymous reviewers evaluating advisory responses to a decision.

ORIGINAL QUESTION: {question}

RESPONSE A: {shuffled_response_1}
RESPONSE B: {shuffled_response_2}
RESPONSE C: {shuffled_response_3}
RESPONSE D: {shuffled_response_4}
RESPONSE E: {shuffled_response_5}

Answer these 3 questions:

1. Which response is strongest and why? (cite specific reasoning, not just "it was thorough")
2. Which has the biggest blind spot? What did it miss or get wrong?
3. What did ALL FIVE miss? What gap exists between all the responses that nobody addressed?

Question 3 is the most important. Read the spaces between the responses.

Output: 1-2 paragraphs per question. Be specific and cite from the responses.
```

## Step 4: Chairman Synthesis

After the peer review, synthesize everything yourself (do NOT spawn another agent):

Output this structure:

```
COUNCIL VERDICT
===============

Question: {original question}

RECOMMENDATION: {clear, actionable recommendation in 1-2 sentences}

KEY INSIGHTS:
- {strongest point from advisors, attributed}
- {second strongest point}
- {what the peer review caught that no advisor saw}

RISKS TO WATCH:
- {top risk from Contrarian, if valid}
- {any risk the peer review surfaced}

NEXT STEP: {one concrete action from the Executor}

DISSENT: {any advisor who disagreed with the final recommendation and why —
          include this even if overruled, so the operator knows the counterargument}
```

## Rules

- ALL 5 advisors MUST run in parallel (single response with 5 Agent calls)
- Peer review MUST be anonymous (shuffle before reviewing)
- The chairman synthesis is YOU, not another agent
- Keep each advisor to 2-4 paragraphs — no essays
- If the question is trivial ("what should I eat for lunch"), say so and skip the council
- Save the verdict to gigabrain: `gigabrain_remember(content="Council verdict on [topic]: [recommendation]", target="project")`
- On Telegram: send a brief "Council convened. 5 advisors analyzing..." before spawning
- Total runtime target: under 3 minutes
