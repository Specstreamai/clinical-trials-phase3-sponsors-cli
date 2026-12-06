# Clinical Trials Phase 3 Sponsors CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `clinical-trial-sponsor-lists` catalog, covering **1,596 verified records** in the full dataset.

* **Full downloadable CSV dataset (1,596 rows, $15 to $99 instant export):** [https://specstream.ai/data/clinical-trial-sponsor-lists/industry-recruiting-phase-3-clinical-trials](https://specstream.ai/data/clinical-trial-sponsor-lists/industry-recruiting-phase-3-clinical-trials)
* **Browse all clinical trial sponsor lists datasets:** [https://specstream.ai/data/clinical-trial-sponsor-lists](https://specstream.ai/data/clinical-trial-sponsor-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search tech --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Clinical Trials Phase 3 Sponsors CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `NCT ID` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Study Title` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Sponsor` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Sponsor Class` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Condition` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Intervention` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Phase` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Study Type` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Status` | Structured field from the live SpecStream clinical trial sponsor lists dataset |
| `Source` | Structured field from the live SpecStream clinical trial sponsor lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/clinical-trial-sponsor-lists)
