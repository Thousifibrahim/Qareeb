# Qareeb

A Ramadan community application with calendar, Quran, event, and user-account features.

## Stack

- React, Vite, and Tailwind CSS
- Flask and SQLAlchemy
- PostgreSQL
- JWT authentication

## Infrastructure

- **Vercel** for the frontend deployment
- **Railway** for the Flask service and PostgreSQL
- **Supabase** for managed data or authentication services where enabled
- Environment-driven API URLs, database URLs, and secret keys

See `RAILWAY_DEPLOY.md` for the deployment flow. Provider credentials and environment values must not be committed; use the tracked `.env.example` files as references.

## Security

- Keep `SECRET_KEY` and `JWT_SECRET_KEY` in provider secrets.
- Configure the frontend `VITE_API_URL` in Vercel.
- Rotate any credential that has appeared in an earlier commit.