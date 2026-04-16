---
model: sonnet
---

# Main Pipeline Command

This pipeline orchestrates all steps using subagents with explicit model assignments.

Do NOT use /model commands or the Skill tool. Instead, use the Agent tool for each step with the `model` parameter set as specified below. Run the steps sequentially and collect each subagent's output before proceeding to the next.

## Step 1 — Haiku

Use the Agent tool with:
- model: "haiku"
- prompt: "You are running as part of a pipeline. This is step 1, running on Haiku model. Please output exactly: 'Step 1 completed on [your model name]', replacing [your model name] with the actual model you are running on."

## Step 2 — Sonnet

Use the Agent tool with:
- model: "sonnet"
- prompt: "You are running as part of a pipeline. This is step 2, running on Sonnet model. Please output exactly: 'Step 2 completed on [your model name]', replacing [your model name] with the actual model you are running on."

## Step 3 — Opus

Use the Agent tool with:
- model: "opus"
- prompt: "You are running as part of a pipeline. This is step 3, running on Opus model. Please output exactly: 'Step 3 completed on [your model name] with high effort level', replacing [your model name] with the actual model you are running on."

## Step 4 — Sonnet

Use the Agent tool with:
- model: "sonnet"
- prompt: "You are running as part of a pipeline. This is step 4, running on Sonnet model. Please output exactly: 'Step 4 completed on [your model name]', replacing [your model name] with the actual model you are running on."

## Summary

After all four Agent calls complete, display a summary table showing the intended model and the actual model reported by each subagent.
