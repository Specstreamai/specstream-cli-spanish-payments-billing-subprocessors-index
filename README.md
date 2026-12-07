# Spanish Payments Billing Subprocessors Index CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish SaaS Subprocessor Intelligence v2 Directory** (118,923 total rows across Spanish localized SaaS subprocessor and DORA lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Payments Billing Subprocessors Index"
```

## Sample Schema

Columns: `company_name`, `domain`, `vendor`, `service_category`, `processed_in`, `auth_label`, `hosting_platform`, `primary_cloud`, `dora_label`, `status`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/es-subprocessor-intel-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
