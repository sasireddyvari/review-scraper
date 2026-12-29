# Product Review Scraper

Flask-based product review extraction with sample product CSV files.

**Status:** Application prototype.

## Problem and approach

Separates review collection from downstream analysis and provides a simple web interface.

## Architecture / workflow

```text
Product query → page retrieval and parsing → extracted reviews → Flask presentation
```

## Advantages and trade-offs

Separates review collection from downstream analysis and provides a simple web interface. Use only authorized sources and respect site terms and rate limits. External pages and legacy dependencies may have changed; no current integration benchmark is established.

## Repository structure

`flask_app.py` — application; `templates/`, `static/` — UI; `requirements.txt` — dependencies; product CSVs — sample results.

## Installation and usage

Use an isolated Python environment, review the historical requirements and run `python flask_app.py` after checking the configuration.

## Testing and benchmarks

Use only authorized sources and respect site terms and rate limits. External pages and legacy dependencies may have changed; no current integration benchmark is established.

## License

No explicit license file was identified in the repository root. Public visibility does not establish permission to reuse the code.
