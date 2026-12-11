# Railway Deployment

This repository supports a Railway deployment for the Flask backend and PostgreSQL database. The frontend can be deployed separately or served from the same service after its production build.

## Required environment variables

- `SECRET_KEY`
- `JWT_SECRET_KEY`
- `DATABASE_URL` (provided by Railway PostgreSQL)
- `RAILWAY_ENVIRONMENT=true`
- `GOOGLE_MAPS_API_KEY` when maps are enabled

Use Railway service variables for secrets. Do not commit `.env` or provider-specific environment files.

## Deployment flow

1. Create a Railway project linked to the repository.
2. Add PostgreSQL to the project.
3. Set the required variables in Railway.
4. Deploy from `main` and verify `/api/health`.
5. Configure the frontend `VITE_API_URL` in the Vercel project.

No passwords or admin credentials should be stored in this guide or repository.