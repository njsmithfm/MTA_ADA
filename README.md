# MTA Accessibility Dashboard

A static SvelteKit page presenting New York City subway accessibility and
equipment operability charts. Data visualizations are hosted by Datawrapper;
the weekly updater refreshes four borough and one systemwide trend chart using
NYC Open Data.

## Website

Install the JavaScript dependencies and start the local development server:

```sh
npm ci
npm run dev
```

Create a static production build with `npm run build`. The `deploy-site`
GitHub Actions workflow publishes the generated `build/` directory to GitHub
Pages when changes are pushed to `main`.

## Chart updates

The `weekly-update` GitHub Actions workflow runs every Monday and can also be
started manually. It fetches the latest MTA data from NYC Open Data and updates
the Datawrapper charts. The workflow requires a `DATAWRAPPER_TOKEN` repository
secret.

To run the updater locally, install [uv](https://docs.astral.sh/uv/), set
`DATAWRAPPER_TOKEN` in your environment (or in a local `.env` file), then run:

```sh
uv sync --locked
uv run --locked python updateCharts.py
```

The `MTA_reports/` directory contains source reports and reference documents.
