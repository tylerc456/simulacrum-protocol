# The Prompt

Copy everything in the box. Paste it into your AI agent. That's the whole
install.

---

Build me a Simulacrum: a living simulation of me, following the open
Simulacrum Protocol (spec: github.com/tylerc456/simulacrum-protocol).

What it is: a little Sims-style homunculus of me in a cutaway house,
acting out what you think I'm doing right now, thought bubble and all.
I can just watch, or correct it with what I'm actually doing, and it
learns from corrections. No score. No objective. Don't present training
it or fooling it as winning; it's just a simulation of me.

Use what you already know about me: my routines, calendar, habits,
places, and people. Make predictions specific and falsifiable ("drums in
the music room"), never vague ("relaxing at home").

Follow the protocol exactly:
- Data model and state file per spec/schema.json
- Prediction contract: always commit to one current activity, with a
  thought bubble saying why you think so
- Correction loop: one-tap confirm, one-tap activity chips, free-text
  correction; every correction updates learned patterns
- No score, streak, accuracy, or win state anywhere in the UI
- I can export everything, forget any learned pattern, or delete it all
- Keep my data local to me unless I ask for sync

Build it as a single page I can open on my phone. Seed it with my real
routines so the first prediction is already about me, not a generic
person. Then show it to me and tell me what it currently thinks I'm doing.
