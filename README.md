[![Version](https://img.shields.io/github/v/release/Screenly/airtable-app)](https://github.com/Screenly/airtable-app/releases/latest)

# Airtable App

![Airtable App Preview](/screenshots/grid-1920x1080.webp)

Displays data from an Airtable base on your Screenly digital signage screens.

## Prerequisites

- [Bun](https://bun.sh/) 1.2+
- [Screenly CLI](https://developer.screenly.io/edge-apps/#getting-started)
- An [Airtable](https://airtable.com/) account with at least one base

## Getting Started

Clone the repository and install dependencies:

```bash
gh repo clone Screenly/airtable-app -- --recurse-submodules
bun install
```

## Development

```bash
bun run dev
```

This generates a `mock-data.yml` file (gitignored), starts the dev server, and starts a local CORS proxy on `http://127.0.0.1:8080`.

For local development without depending on the Screenly backend, use the [mock-server](mock-server/README.md). It simulates the Screenly OAuth service by running a local Authorization Code + PKCE flow against Airtable and serving the resulting tokens to the Edge App.

After `mock-data.yml` is generated, fill in your values under `settings`:

```yaml
settings:
  base_id: '<your Airtable base ID>'
  display_errors: 'false'
  override_locale: ''
  override_timezone: ''
  refresh_interval: '30'
  screenly_oauth_tokens_url: 'http://localhost:3000/'
  view_id: '<your Airtable view ID>'
```

## Building

```bash
bun run build
```

## Type Checking

```bash
bun run type-check
```

## Linting & Formatting

```bash
bun run lint
bun run format
```

## Testing

```bash
bun run test
```

## Screenshots

```bash
bun run screenshots
```

## Deployment

```bash
screenly edge-app create --name airtable-app --in-place
bun run deploy
screenly edge-app instance create
```

### Releasing

Pushes to `main` start a stage deploy, which waits for approval. To release to production, tag a commit on `main` and push the tag (the workflow refuses tags not on `main`); the production deploy also waits for approval:

```bash
git checkout main && git pull
git tag v26.10.0
git push origin v26.10.0
```

Then publish a GitHub Release whose notes list the pull requests merged since the previous release. Add `--draft` to review the notes before publishing:

```bash
gh release create v26.10.0 --verify-tag --generate-notes --title v26.10.0
```

## Configuration

| Setting             | Type   | Required | Description                                                                                              |
| ------------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------- |
| `access_token`      | secret | No       | For testing only. In production, the access token is fetched dynamically via the Screenly OAuth service. |
| `base_id`           | string | Yes      | Airtable base. Selected via dropdown in the Screenly dashboard.                                          |
| `display_errors`    | string | No       | Display errors on screen for debugging (`true`/`false`). Default: `false`                                |
| `override_locale`   | string | No       | Override the locale for date formatting (e.g. `en-US`, `fr`). Defaults to GPS-based detection.           |
| `override_timezone` | string | No       | Override the timezone for date formatting (e.g. `America/New_York`). Defaults to GPS-based detection.    |
| `refresh_interval`  | string | No       | How often (in seconds) to refresh Airtable data. Default: `30`                                           |
| `sentry_dsn`        | secret | No       | Sentry DSN for error reporting (global setting). When empty, no errors are sent.                         |
| `view_id`           | string | Yes      | Airtable view. Selected via dropdown in the Screenly dashboard. Supports grid and kanban views.          |

## Limitations

- A maximum of 100 records are fetched per refresh. Tables with more than 100 records will be truncated.

## Authentication

This app uses the Screenly OAuth service to obtain an Airtable access token at runtime. For local development, the `mock-server` acts as a stand-in for that service.

## Finding Your IDs (Local Development)

When running locally, `base_id` and `view_id` must be set manually. Navigate to
your view in Airtable. Both IDs are present in the URL:

```
https://airtable.com/appXXXXXXXXXXXXXX/tblXXXXXXXXXXXXXX/viwXXXXXXXXXXXXXX
                     ^^^^^^^^^^^^^^^^^^                     ^^^^^^^^^^^^^^^^^^
                     Base ID                                View ID
```

| Prefix | Entity |
| ------ | ------ |
| `app`  | Base   |
| `viw`  | View   |
