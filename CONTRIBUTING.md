# Contributing

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cd frontend && npm install
```

## Workflow
1. Branch from `main` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`, `test/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
```bash
pytest tests/
cd frontend && npm run lint
```
4. Open a pull request into `main` using the template. CI must pass and review comments (including CodeRabbit's) should be addressed before merging.

## Tests
- Backend tests live in `tests/` (pytest, `pytest.ini` at the root).
- Add or update a test for every bug fix and new endpoint.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
