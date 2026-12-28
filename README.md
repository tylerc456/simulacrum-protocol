# Simulacrum Protocol

A tiny open protocol for building a living simulation of a person.

Open the app. See a little homunculus of yourself going about its day,
acting out what your AI thinks you are doing right now. Watch, or correct
it with what you are actually doing. It learns. There is no score. There
is no objective. It is just a simulation of you.

## The idea in one paragraph

Personal AI agents already hold a model of their user: routines, calendar,
habits, places, people. Simulacrum makes that model visible and playable.
The simulation predicts; reality disagrees; the user corrects with one tap;
the model improves. People may try to train it to accuracy, or deliberately
do unpredictable things to fool it. Neither is presented as winning. The
game emerges on its own.

## How it spreads

No app install. A person pastes one prompt into whatever AI agent they
already use. The prompt is fully transparent: it names this protocol and
asks the agent to build a Simulacrum following the spec. Because every
agent builds to the same spec, every simulation is compatible: same data
model, same correction loop, same export format. Simulations can later
visit each other.

See [PROMPT.md](PROMPT.md) for the copy-paste prompt.

## What's here

- `PROMPT.md` — the viral prompt. Copy, paste into any agent, get a Simulacrum.
- `spec/SPEC.md` — the protocol: data model, prediction contract, correction
  loop, privacy rules, interoperability.
- `spec/schema.json` — JSON Schema for a Simulacrum state file.
- `examples/tyler.json` — a worked example state.
- `template/` — a minimal single-file reference implementation any agent
  can copy and personalize.

## Principles

1. **No score, no objective.** Never show accuracy, streaks, or win states.
2. **Prediction first.** The simulation always commits to a guess about
   what the person is doing now. Vague is failure.
3. **Correction is one tap.** Confirming or correcting must cost less
   effort than ignoring it.
4. **The person owns the model.** Export everything, forget anything,
   delete everything, any time.
5. **Transparent by construction.** The prompt names the protocol. Nothing
   hidden steers the agent.
6. **Local-first.** State lives with the user or their agent. Sync is
   opt-in, never required.

## License

MIT. Build on it.
