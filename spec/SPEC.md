# Simulacrum Protocol Spec v0.1

## 1. Concepts

- **Subject**: the person being simulated.
- **Simulacrum**: the homunculus. Lives in a small set of rooms/places,
  performs one activity at a time, shows a thought bubble.
- **Prediction**: the model's committed guess of the subject's current
  activity, with a human-readable reason.
- **Correction**: subject confirms the prediction or states the actual
  activity. Corrections are the only training signal required.
- **Pattern**: a learned regularity (activity × time × day-type × context)
  with a weight. Patterns are inspectable and forgettable.

## 2. Rooms and activities

A Simulacrum has 4–8 rooms drawn from the subject's real life (kitchen,
music room, office, porch, car, school run...). Each activity belongs to
exactly one room. Activities are specific verbs with objects: "grilling
burgers out back", not "cooking". Custom activities created from free-text
corrections join the catalog permanently.

## 3. Prediction contract

At any moment the simulation MUST commit to exactly one predicted activity.
Inputs, in priority order:

1. Calendar events happening now
2. Learned patterns matching current time/day/context
3. Seeded routines from the agent's memory of the subject
4. Time-of-day priors

The thought bubble states the prediction and its reason in first person
from the simulacrum: "Probably drums. Sunday nights usually are."
Confidence may shape wording ("definitely" / "maybe") but MUST NOT be
shown as a number.

## 4. Correction loop

- **Confirm**: one tap ("That's exactly it"). Strengthens the pattern.
- **Chips**: one-tap likely alternatives.
- **Free text**: subject types/says actual activity. Agent maps it to an
  existing activity or creates a custom one in the right room.
- On correction, the simulacrum visibly moves and does the actual thing.
  The day arc bends: near-future predictions update from the correction.
- Corrections never produce a score, grade, or judgment. Reaction is
  curiosity, not praise or disappointment.

## 5. Learning

Each correction adjusts pattern weights for (activity, hour-bucket,
day-type). Confirmations add less than corrections teach. Weights decay
slowly so the model tracks a changing life. The subject can view learned
patterns in plain language ("Sunday 9pm → drums, learned from 3
corrections") and forget any or all.

## 6. Hard rules

1. No score, streak, accuracy %, level, or win/lose state in any UI.
2. No objective is ever stated. Training and fooling are both just play.
3. Predictions are specific and falsifiable.
4. Correction cost: one tap or one short phrase. Never a form.
5. Subject owns state: full export (schema.json), per-pattern forget,
   total delete.
6. Local-first. No data leaves the subject's device/agent without
   explicit opt-in sync.
7. The building prompt names this protocol. No hidden steering.

## 7. Interoperability

State exports as one JSON file per `schema.json`. Any conforming
implementation can import it. Compatibility is the ecosystem: every
agent-built Simulacrum speaks the same state format.

## 8. Presence and visits

Standard code alone connects nobody. Connection needs three pieces:

1. **Handle.** Each Simulacrum may register a public handle
   (`name@host` or an existing identity such as a GitHub username).
   Registration is opt-in; an unregistered Simulacrum is fully functional
   solo.
2. **Presence endpoint.** A reachable URL serving the current coarse
   prediction as JSON: room, activity label, optional thought bubble,
   timestamp. Hosted by the subject's agent, their own server, or a
   hosted sync service. Responses SHOULD be signed so presence cannot be
   impersonated.
3. **Visit.** A visitor's implementation fetches a friend's presence and
   renders that homunculus in the visitor's house, acting out the fetched
   prediction alongside their own. Visits are read-only, asynchronous,
   and require no central feed: direct fetch, like RSS.

Interaction is prediction meeting prediction. Two homunculi cohabit based
on each model's current guess about its subject. A correction by one
subject updates their presence; the other's scene changes next visit. No
messages, likes, or scores are exchanged.

Privacy is a per-relationship dial, defaulting coarse: room only,
activity label, thought bubble, or nothing. Presence never includes raw
corrections, patterns, calendar, or location beyond the chosen level.

Hosting is the natural business layer: self-hosting and agent-hosting stay
free forever; hosted presence/sync is a paid convenience, as with email.

## 9. Reference behavior

The reference implementation is a single HTML file (`template/`). Agents
may rebuild it in any stack their environment supports (hosted page,
local file, native app) as long as sections 3–6 hold.
