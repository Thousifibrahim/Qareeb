# Qareeb

A public presentation repository for the Qareeb Ramadan community application, covering calendar, Quran, event, and user-account experiences.

## Stack

- React, Vite, and Tailwind CSS
- Flask and SQLAlchemy
- PostgreSQL-compatible data layer
- JWT authentication

## Deployment architecture

- **Vercel** serves the frontend application.
- **Render** runs the active backend service.
- **Supabase** can provide managed data or authentication services through provider-side configuration.
- Railway configuration remains in the repository as a legacy deployment option; the current Railway workspace is inactive and is not the production backend.

Live frontend: [https://useqareeb.vercel.app](https://useqareeb.vercel.app)

All API URLs, database URLs, secret keys, SMTP values, and provider credentials must remain in the hosting dashboards. `.env.example` files document required variable names only.

## Security

Do not commit production credentials, admin credentials, database connection strings, or provider tokens. Rotate any value that appeared in an earlier commit, even if it has been removed from the current branch.