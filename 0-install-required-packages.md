# Claude API Jupyter Setup

```bash
cd /home/nrm/NRM/anthropic/building-with-the-claude-api
python3 -m venv .venv
source .venv/bin/activate
pip install ipykernel anthropic python-dotenv
python -m ipykernel install --user --name=claude-api --display-name="Python (claude-api)"
```

## What this does

1. **Creates isolated Python environment** (`.venv`)
2. **Installs**:
   - `anthropic` - Claude API SDK
   - `ipykernel` - Jupyter kernel support
   - `python-dotenv` - Load API keys from `.env` file
3. **Registers custom Jupyter kernel** named "Python (claude-api)"

## Result

Launch Jupyter and select **Python (claude-api)** kernel to use Claude API in notebooks.

## Typical `.env` file
```bash
ANTHROPIC_API_KEY=your-api-key-here
```