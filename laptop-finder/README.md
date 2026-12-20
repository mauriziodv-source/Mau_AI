# Laptop Finder Agent

An AI agent that finds work laptops on sale in Israel, checks each listing against hard requirements, and ranks the results in an interactive control panel. Built as part of an AI-architecture course (lessons on single agents, verifiers and unattended operation).

**Live panel:** https://mauriziodv-source.github.io/Mau_AI/laptop-finder/

## What it does
- Searches Israeli retailers and price-comparison sites (Zap, KSP, Ivory, Bug and others) for Windows laptops between ₪2,500 and ₪4,000.
- Checks every listing against hard requirements: price ≤ ₪4,000 incl. VAT, Windows included, built-in HDMI, USB-C charging, SSD, new condition.
- Scores the survivors on build quality, performance, future-proofing, screen, storage and price.
- Sends the shortlist to an independent **verifier sub-agent** that re-checks each laptop before anything is shown.
- Writes `results.json`, which the control panel reads.

The user profile is a hardware electronics engineer (office apps, lab tools, PCB design in Altium/KiCad/OrCAD), so durability matters more than the lowest price.

## Files
| File | What it is |
| --- | --- |
| `agent_instructions.md` | The agent's full instructions: requirements, scoring, verifier, output format, rules |
| `CLAUDE.md` | Short standing rules for the agent |
| `spec.md` | The feature spec (v2, with section 9: unattended operation) |
| `results.json` | The latest search results (searched 2026-12-06) |
| `index.html` | The control panel as a live page; loads `results.json` automatically |
| `control_panel.html` | The same panel for local use (load `results.json` with the button) |
| `app/index.html` | Earlier version of the panel |
| `control_helper.py` | Local helper so the panel can pause the agent and set its schedule |
| `schedule_check.py` | Checks `control/schedule.json` |
| `.claude/skills/` | Skills: `unattended-spec`, `wake-routine`, `make-nights` |
| `templates/` | Section 9 template, review sheet, autonomy cases, decision record |
| `control/`, `inbox/`, `nights/`, `state/`, `output/` | Working folders for unattended runs |

## Using the control panel
**Online:** open the live link above. Filters (price, RAM, storage, CPU tier, screen, brand, warranty) and trade-off sliders re-rank the laptops instantly. Select 2–3 laptops to compare them side by side.

**Locally:** open `control_panel.html` in a browser and press **Load results.json**.

The pause and schedule controls only work locally. They need the helper running on your own computer:
```
python control_helper.py
```
Keep that window open while you use the panel. The helper listens on 127.0.0.1 only.

## Notes
- Prices in Israel change often; every offer in `results.json` carries the date it was checked.
- The agent never logs in to sites, rejects cookies, and marks missing data as "unverified" rather than guessing.
