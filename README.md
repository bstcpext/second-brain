# sb

## Installation

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd sb
uv sync
```

## Usage

Via the CLI entrypoint:

```bash
uv run sb
```

With dev environment variables:

```bash
uv run --env-file .env sb
```

Via the Python module:

```bash
uv run python -m sb
```

## Environment Variables

Copy `.env.example` to `.env` for development defaults:

```bash
cp .env.example .env
```

Note: `uv run --env-file .env` loads the dev environment explicitly — variables are not auto-loaded.

| Variable    | Default    | Description                                             |
|-------------|------------|---------------------------------------------------------|
| `LOG_LEVEL` | `INFO`     | Console log level. Set to `DEBUG` in `.env` for verbose output. |
| `LOG_FILE`  | `app.log`  | Path to the log file.                                   |

## Testing

Run tests:

```bash
uv run pytest
```

Run tests with coverage:

```bash
uv run pytest --cov
```

## Documentation

Preview docs locally:

```bash
uv run python scripts/serve_docs.py
```

Build static docs:

```bash
uv run mkdocs build
```
