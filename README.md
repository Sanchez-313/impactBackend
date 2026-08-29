# impactBackend

Django API for [ImpactMatch](https://spiffy-gingersnap-8d4ab2.netlify.app).

- Live API: https://impactbackend-production.up.railway.app
- Frontend repo: https://github.com/SirPyae013/CURSOR_H

## Railway

Root directory is this repo. Start command is in `railway.toml`.

Set these variables on Railway (do not commit `.env`):

- `DEBUG=False`
- `DJANGO_SECRET_KEY`
- `ALLOWED_HOSTS` = your Railway host
- `CORS_ALLOWED_ORIGINS=https://spiffy-gingersnap-8d4ab2.netlify.app`
- `OPENAI_API_KEY` (optional)
