# Elevator Simulation — Model Comparison

Single-file HTML/CSS/JS elevator simulations generated from the same prompt by different AI models.

**Live demo:** https://trkaplan.github.io/elevator-simulation/

## The prompt

See [elevator-test.txt](elevator-test.txt): spawn N people on random floors; three elevators, each carrying only one person at a time; leftover people wait for the next car; hover a person to see their destination floor.

## Demos

| File | Model |
|------|-------|
| [elevator-fable-5-high.html](elevator-fable-5-high.html) | Claude Fable 5 (reasoning: high) |
| [elevator-grok-45.html](elevator-grok-45.html) | Grok 4.5 |

`index.html` is a small landing page linking to both.

## Run locally

Just open `index.html` in a browser — no build step, no dependencies.
