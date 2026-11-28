# AWS Viva Deployment

Use Docker Compose to deploy SpiderChat on the AWS server. Keep the live
administrator password outside Git; store it as an AWS secret or in a protected
`.env` file on the server.

## First deployment

1. Clone this repository on the AWS host.
2. Create a root `.env` file next to `docker-compose.yml` (this file is ignored
   by Git):

   ```env
   ADMIN_EMAIL=viva.admin@spiderchat.local
   ADMIN_PASSWORD=<set-a-strong-private-password>
   ```

3. Start the services:

   ```bash
   docker compose up -d --build
   ```

4. Open the configured domain (or `http://SERVER_IP:8080`) and sign in with the
   values above.

## Important notes

- The `ADMIN_EMAIL` and `ADMIN_PASSWORD` variables create an admin only when
  the database has no users. They are intended for the first boot of a fresh
  deployment.
- Never commit the server `.env` file, a production password, API key, Meta
  token, or encryption key.
- For production HTTPS, follow `DEPLOY.md` and use the production Docker
  Compose overlay with a domain name.
