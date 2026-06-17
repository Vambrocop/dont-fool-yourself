# Don't Fool Yourself

> "The first principle is that you must not fool yourself — and you are the easiest person to fool."
> — Richard Feynman, *Cargo Cult Science* (1974)

A [Claude Code](https://claude.com/claude-code) skill and methodology for building statistical and empirical analyses that **don't fool you**.

Most analysis mistakes aren't math errors — they're self-deception: p-hacking, the garden of forking paths, backtest overfitting, multiple testing without correction, reading discovery off in-sample fit, and quietly editing the record when results disappoint. This skill makes an agent (or you) **earn belief** in any new finding by passing a falsification battery *before* it is allowed to count. The default verdict is "not yet shown," not "looks significant."

It was born in quantitative finance but is deliberately **domain-agnostic** — the same gates apply to ecology, epidemiology, and the social sciences. Anywhere you turn data into a claim, you are the easiest person to fool.

## What it enforces

A new finding is **guilty until proven innocent**. It must survive the gates relevant to it:

| Gate | What it kills |
|---|---|
| Negative control / placebo | spurious structure, leakage, pipeline bugs |
| Proper counterfactual (event-study DiD) | confounding, trends mistaken for effects |
| Multiple-testing correction (FDR) | the garden of forking paths, cherry-picking |
| Out-of-sample (walk-forward) | overfitting, the in-sample illusion |
| Backtest deflation (Deflated Sharpe / CPCV) | backtest overfitting under many trials |
| Honest intervals (conformal) | false precision |
| Tail modeling (EVT) | "it never happens" risk |

Plus two disciplines underneath all of them:

- **Pre-registration** — write the hypothesis, the test, and the kill criterion *before* you run it.
- **Append-only ledger** — log predictions before outcomes; never edit history. A record you can quietly change is not a record.

See [`SKILL.md`](SKILL.md) for the operational checklist and [`references/honesty-gates.md`](references/honesty-gates.md) for each gate in depth.

## Install (Claude Code)

```bash
git clone https://github.com/Vambrocop/dont-fool-yourself ~/.claude/skills/dont-fool-yourself
```

Restart your session; the skill activates when you start building or validating an empirical claim. On Windows, `~/.claude` is `C:\Users\<you>\.claude`.

You don't need Claude Code to use it — `SKILL.md` and `references/` read as a standalone methodology.

## License

MIT — see [LICENSE](LICENSE).

## Credit

Distilled from the honesty gates of the **Alpha Lab** market-analysis project. Named for Feynman's first principle.
