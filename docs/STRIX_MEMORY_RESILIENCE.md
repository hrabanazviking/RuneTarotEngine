# Strix memory resilience: RuneTarotEngine

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README.md](https://github.com/hrabanazviking/RuneTarotEngine/blob/e13e4b5c52105e883d8c1a73950775e09d6e8cb4/README.md) at `e13e4b5c52105e883d8c1a73950775e09d6e8cb4`.

Keep deterministic Book T readings independent from optional model work: page history/export reads, stream export, and distinguish configured remote interpretation from any future opt-in local adapter that must obtain a lease. Test long saved history and resumed exports with interpretation disabled; fixed seed must keep same spread and output ordering.
