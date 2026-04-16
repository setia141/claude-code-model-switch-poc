---
model: sonnet
---

# Pipeline with Model Switching

This pipeline runs each step on a dedicated subagent with the correct model.

Do NOT use /model commands or the Skill tool. Use the Agent tool for each step with the `model` parameter set as specified. Run steps sequentially, waiting for each subagent to complete before starting the next.

---
## Step 1 — Haiku

Use the Agent tool with:
- model: "haiku"
- prompt: "You are running as part of a pipeline. This is step 1, running on Haiku model. Please output exactly: 'Step 1 completed on [your model name]', replacing [your model name] with the actual model you are running on."

Report the subagent's output, then continue.

---
## Step 2 — Sonnet

Use the Agent tool with:
- model: "sonnet"
- prompt: "You are running as part of a pipeline. This is step 2, running on Sonnet model. Please output exactly: 'Step 2 completed on [your model name]', replacing [your model name] with the actual model you are running on."

Report the subagent's output, then continue.

---
## Step 3 — Opus

Use the Agent tool with:
- model: "opus"
- prompt: "You are running as part of a pipeline. This is step 3, running on Opus model. Please output exactly: 'Step 3 completed on [your model name] with high effort level', replacing [your model name] with the actual model you are running on."

Report the subagent's output, then continue.

---
## Step 4 — Sonnet

Use the Agent tool with:
- model: "sonnet"
- prompt: "You are running as part of a pipeline. This is step 4, running on Sonnet model. Please output exactly: 'Step 4 completed on [your model name]', replacing [your model name] with the actual model you are running on."

Report the subagent's output, then continue.

---
## Summary

Display a table confirming the intended model and actual model reported by each subagent.
