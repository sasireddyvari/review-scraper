# Product Review Scraper

Flask-based product review extraction with sample product CSV files.

## Implemented capabilities

- Developed a Flask application for collecting and presenting product reviews.
- Prepared extracted review datasets for downstream analysis.

## Workflow

```text
Product query → page retrieval and parsing → extracted reviews → Flask presentation
```

## Usage considerations

Use authorized sources and respect site terms and rate limits. External page changes can affect extraction.

## Repository structure

`flask_app.py` — application; `templates/`, `static/` — UI; `requirements.txt` — dependencies; product CSVs — sample results.

## Installation and usage

Use an isolated Python environment, review the requirements and run `python flask_app.py` after checking the configuration.
