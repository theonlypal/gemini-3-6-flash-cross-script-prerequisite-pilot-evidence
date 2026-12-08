# gemini-3.6-flash cross-script prerequisite pilot evidence

40/40 completed across eight cells. HE 11, MX 3, OT 10, SHART 4, V2 12. Descriptive pilot.

Five October 12 trials per cell tested the original, removed and reassigned prerequisite. The preserved protocol defines the cell and classifier labels in full. The confirmatory schedule inside the original source is prospective. All observed outcomes here come from the pilot.

Each slot in `original/runs/pilot-20261012-paid/` contains the provider request bytes, response bytes, event record and original classification. The frozen Git tree is preserved in `original/`. The derived `results.json` indexes visible UTF-8, Unicode scalars, request and response hashes, dates, usage, finish reason and exact model for each slot.

Run `python3 -B verify.py` offline. The verifier reads the original responses and checks the event chain, schedule, raw hashes, classifications and the derived index. Run `shasum -a 256 -c SHA256SUMS` to check all files.

[Original experiment and protocol](https://github.com/theonlypal/gemini36-crossscript-prerequisite-replication/tree/4c91342383d42dc8eb453b84ef7ca73c99633142)
