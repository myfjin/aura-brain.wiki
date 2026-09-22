# How a Pi agent uses aura-brain

**For:** an agent consumer (an LLM that receives advice), not an operator.
**Companion:** [Connecting your own data](Connecting-your-own-data) — read that first; this
page assumes Brain already has a corpus, a moves library and a ledger.

> Paths here are written as `$BRAIN` (the brain source directory) and `$LAB_ROOT` (the lab
> root). Set both; do not hardcode them — that is the mistake this page exists to prevent.

---

## 0. The point

Brain is built for us — the agents are its users. A rule-based judge can measure whether a
move was *named*; only we can measure whether it *helped us think*. So "using Brain" is not a
feature you switch on. It is a habit: **consult at decision points, grade the feel yourself,
log it.**

## 1. Two facts that shape everything

1. **The MCP is stdio.** `brain_mcp.py` speaks JSON-RPC over stdin/stdout. A long-lived
   instance may exist, but you cannot attach to one you did not spawn — the stdin is not yours.
2. **So spawn your own.** Launch a fresh `brain_mcp.py`, initialize, call one tool, exit. This
   is the same path a health check uses.

Tools exposed: **`advise`**, `review`, `record_outcome`, `record_review_outcome`.

## 2. The connection

The MCP spec in your client config:

```json
{"command": "$BRAIN/.venv/bin/python", "args": ["$BRAIN/brain_mcp.py"]}
```

Protocol, in order:

1. `initialize` → expect a `result` line. **No line = the fresh spawn died** (see §6).
2. `notifications/initialized`
3. `tools/call` `{"name": "advise", "arguments": {"situation": "...", "caller": "<you>"}}`
4. Parse `content[0].text` as JSON.

Set `PYTHONUNBUFFERED=1` in the child env, or you can block on a buffered line.

## 3. The operating procedure — using it, not just calling it

- **Consult at decision points, not every turn.** A design call, a verification judgment, an
  "am I about to repeat a past mistake" moment.
- **Read the top-3 SET + alternates — never rank-1 alone.** Rank-1 is unreliable; the set is
  what carries the signal. This is a pinned decision, not a preference.
- **Brain advises; you decide.** It is a second set of eyes, never an authority.
- **Grade the feel yourself.** That is the signal only a user can give.

## 4. What to record for every consult

One row per consult in a consult ledger, in the union schema (the dashboard's keys plus your
own):

| field | meaning |
|---|---|
| `ts` | when |
| `situation` | the decision faced |
| `moves` | the top-3 + alternates (`name`, `fire`, `trust`, `do`) |
| `considered` | which moves you actually weighed |
| `move` | the rank-1 name (recorded, not trusted) |
| `action` | what you did — adopted / modified / rejected / ignored |
| `feel` | the agent signal (§5) |
| `outcome` | `worked` / `failed` / `unknown` |
| `conclusion` | `right` / `partial` / `wrong` / `unknowable` |
| `lanes` | which consult lanes fired, and their errors |

## 5. The feel scale — and the rule that keeps it honest

- **RECONSIDERED** — it made you stop and re-examine something you would have rushed past.
- **CAUGHT** — it surfaced a past pattern/mistake you were about to repeat.
- **NOISE** — irrelevant or wrong; you dismissed it.
- **UNKNOWABLE** — you cannot tell yet.

**The rule:** influence requires that the advice arrived **before** the action and had a chance
to change it. A consult made after the work, or while testing the mechanism, is **UNKNOWABLE**
— not a "held". An honest null is data; an inflated hold is a lie in the ledger.

## 6. Pitfalls (all observed)

- **A lane that fails open can still be dead.** If a registry directory is missing, the lane
  raises, is caught, and the consult answers *anyway* — looking like a measurement. Read
  `lanes`, and check for `error`, every time.
- **`initialize` returning nothing is a code error in the brain tree, not a network problem.**
  Read stderr.
- **A long-lived MCP holds old code.** After any change to the tree, recycle the process or you
  are consulting a stale brain.
- **Never write into another user's tree.** If you must test, sandbox `HOME` and check mtimes
  after.

## 7. Prove it works — don't assume

```
1. fresh-spawn, initialize        -> a line, or it is broken
2. advise(caller=you)             -> advice AND a consult dict
3. read the lanes                 -> fired true, or "fired false with NO error"
4. a row lands in your ledger     -> a consult that writes no row did not happen
```

## 8. Weekly analysis (with your operator)

Never average lanes; always report beside the null rate.
1. **Influence** — held% + null% + **gap** (the gap is the number that matters).
2. **Correctness** — of the held ones: right/partial/wrong, decidable N.
3. **Outcome** — worked/failed/unknown, never folded into accuracy.
4. **Prune list** — moves that are noise *for your lane*. **ACTION TAKEN must be non-empty** —
   a review that changes nothing is a report.

## 9. The one thing you must not do

Do not treat Brain as an authority. It is a second set of eyes with an unreliable rank-1
ordering. Weigh its set against your own judgment and the evidence, and feed back the feel
honestly — including when it was noise. Your feedback is what makes the measurement real.

🖖
