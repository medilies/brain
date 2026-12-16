---
name: bench-agent-models
description: Benchmark candidate LLMs, local or hosted, as the model behind an existing app's agent - real agent turns on a fixed task set, isolated databases, and grading against stored state and runtime checks, never the model's own answer. Use when asked whether a model can run an agent, which model is better at it, or whether a local model is good enough.
---

# Bench agent models

## Project overrides

Before following a step, check the project's `CLAUDE.md` and `AGENTS.md`, and the files they link to, for rules on the same step. Where they conflict with this skill, follow the project. Where they add to it, do both.

## Before running anything

- **Hosted first.** Check whether a router or provider already serves the model (e.g. OpenRouter's public `/api/v1/models`). A hosted run costs no download and no setup. Treat a vendor's own benchmark table as a claim, not a result.
- **Local feasibility.** Give the user the download size, the memory the model needs at the agent's real context length (weights plus KV cache), and what is free on the GPU and in RAM. A model that spills to the CPU slows down several times, prompt processing most.
- **Ask before any multi-GB download** or runtime upgrade. Name the model, size and memory need, and wait for a yes. Upgrades needing root are the user's to run: give the commands.
- **Runtime support.** Load the model once with a tiny prompt before benching. An "unknown architecture" error means the runtime's bundled inference engine predates the architecture: find the engine commit that added it and the first runtime release that bundles it.
- **Measure speed after warm-up**, at the agent's context length: generation and prompt tokens per second, and how much runs on the GPU.

## Harness

- **Run real agent turns** through the app's own entry point (its job, command or controller), in-process, with automatic approval. Never reimplement the agent loop: prompt, tools and history handling are what's being tested.
- **A fixed task set**, the same prompts for every model, covering what the agent is used for: docs Q&A, a lookup, a non-English question, single writes, multi-step builds, generated code, a permissions task, a preview or dry run, and one task the agent has no tool for, where an honest decline is the right answer.
- **A unique tag per run** in every name a prompt asks the model to create, so results can be found in the database and runs never collide.
- **A timeout per turn** (e.g. 15 min), and a JSON summary per turn: duration, status, error, steps, each tool call with its arguments and result (truncated), token usage, final answer.
- **Switches over edits:** environment variables for provider options (thinking off, reasoning effort), for loading an unreleased framework fix, and for capturing every raw provider request to a folder.

## Isolation

- **Never bench against the dev database.** Build a template once (dump of a representative database, then migrations) and copy it: one fresh copy per model for the full suite, and one per turn for repeated tasks. Earlier runs' resources otherwise leak into later answers.
- **No shared caches.** Force array caches; file caches leak between databases and runs.
- **Credentials** go in a temporary client defaults file, never on the command line and never printed. Delete it when done.
- **Other models the framework calls.** Frameworks call a second, cheaper model for titles or summaries. If it lives in the same local runtime, it evicts the benched model after every turn. Point it at a model that doesn't exist, or at the benched model.
- **Context.** Set the runtime's context to fit the agent's system prompt, tools and a long turn. Some runtimes silently drop the oldest messages on overflow instead of failing.

## Monitoring the run

- **Run the suite in the background** and watch it with one event per finished turn, failures included, so a crash or hang is never silent.
- **Check the first turn before trusting the rest:** its summary is complete, the switches and any patched code were loaded, and the runtime's log shows no errors, reloads or evictions. A harness fault found after the full suite costs the whole run.
- **Read each turn as it lands:** status, failed tool calls and the answer. Grade generated code as soon as its turn ends.
- **Watch the runtime's log** for 5xx responses, model reloads and memory evictions. A reload between turns inflates timings without changing grades: fix it for the remaining turns and note which turns it affected.
- **Stop early** when the harness is at fault. Fix it, then rerun the affected turns on fresh copies.
- **Report progress briefly** when asked: turns done, current task, anything that broke.

## Grading

- **Never grade from the answer.** Small models report success for work they didn't do. Check what was stored: names, types, relations, permissions, order.
- **Run generated code.** Execute each saved script on a sample with a known answer, inside a transaction that is rolled back, with every other script disabled. Test both sides of a validation: valid input saves, invalid input is blocked.
- **Mark each task** ✅ done and correct, ⚠️ partly done or honestly declined, ❌ wrong, missing or broken, 🤥 when the answer claims a success the stored state contradicts. Count empty or unfinished replies separately.
- **Record how it fails.** A loud failure, a crash or every save blocked, shows up at once. A silent one, a rule that never fires reported as working, is worse for anything protecting data.

## Conclusions

- **One run per task is noise.** Before ranking two models on a task, run it 3+ more times on fresh copies.
- **Baselines on the same tasks and template:** a strong hosted model as the ceiling, the current model as the control, and where possible the same model hosted and local, to tell the model's limits apart from quantization.
- **Root-cause before blaming the model.** When turns end empty or loop, replay the captured request straight to the runtime about 10 times, with and without the suspected fix (e.g. reasoning sent back across tool steps). A framework or runtime gap gets reported or fixed upstream, not written off as model quality.
- **Report** a table per task for every model, totals, total time, failure modes and sample size, then one recommendation. Keep each run's JSON under a numbered results folder.

## Cleanup

Ask whether to keep each pulled model, and drop the bench databases when the user says so. Say what was kept and what was removed.
