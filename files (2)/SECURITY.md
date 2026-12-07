# Security Policy

## Reporting a vulnerability
Please do **not** open a public issue. Email **[REPLACE: team contact email]** with a description,
steps to reproduce and the affected part. We aim to acknowledge within 7 days.

## Supported versions
Only the latest version on the `main` branch receives fixes.

## Developer checklist
- Never commit `.env`, keys, passwords or database dumps (use `.gitignore`).
- Set `DEBUG=False` and a strong `SECRET_KEY` in production.
- Set `ALLOWED_HOSTS` and serve over HTTPS.
- Keep dependencies updated (`pip list --outdated`, `npm audit`).
- Validate input on both Django API and React forms.
