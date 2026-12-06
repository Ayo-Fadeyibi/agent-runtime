> **Research prototype for learning.** It is not a medical device and must not give diagnoses or treatment advice. No real patient data is used anywhere in this project.

# agent-runtime

**Project C: Nervous system.** An agent runtime on Linux (first on the Mac, then on the Pi). It loads tools from a local `tools/` folder, lets the model call them, runs tasks with a simple scheduler, restricts what each agent may do, and records timings. Part of the `care-companion` project, and a first step towards an agent-first OS.

## Scope
1. Load tools from `tools/`; each tool has a description and parameters
2. Let the model call tools
3. Run several tasks at once with a simple scheduler, including a timed `morning_routine`
4. Permissions per agent: an allowed-tools list, timeouts, and a log of every call
5. Record timings so you can see where time goes (model vs tools vs motors vs I/O)
6. A small local store for the persona and per-person profiles

## Interfaces (fixed)
- The model: one function, text in, text or a tool call out.
- The robot: `look`, `turn`, `move`, `say`, `express(name)`, plus optional read-only `read_sensor()`. Nothing else.
- `express` takes only names from the fixed animation list; the runtime rejects anything else.

## Design (one page, Week 6)
Task = process, tool call = syscall. Describe the task queue, tool registry, permissions and memory here, where the persona and profiles live, and how the safety layer sits in front of the personality layer. The safety layer always runs first.

## Tool format (example, change it as you design)
```yaml
name: say
description: Speak a short sentence aloud.
parameters:
  text: {type: string, max_length: 300}
permissions: [robot.speak]
```

## Privacy rules
- Everything stays on the device. No cloud services.
- Each person's memory is a separate store encrypted with their own passphrase. "Forget me" deletes the whole store.
- Log tool names and durations, **not** conversation text.
- Stores, profiles, transcripts and logs are in `.gitignore`. Never commit them, and keep test transcripts out of the repo.

## What works / what does not / what I would change in a real OS (Week 13)

## Layout
- `runtime/` the runtime code
- `tools/` the local tools folder the agent can be taught
- `tests/` including the guardrail and memory tests
- `docs/` the design page and charts
