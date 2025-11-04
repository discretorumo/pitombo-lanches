# INSTALL (Quickstart) — Complete Delivery Platform

This guide shows how to run the platform locally for development (API + Admin + simple frontend). It assumes you have Node.js (>=16), PostgreSQL and Docker available.

## 1) Clone repository
```bash
git clone https://github.com/yourproject/delivery-platform.git
cd delivery-platform
```

## 2) Prepare environment
Copy the example .env and fill real values:
```bash
cp .env.example .env
# Edit .env with your DB credentials and AWS keys
```

## 3) Database
Create the database and run migrations (example using psql):
```bash
# create DB (adjust user/port/name)
createdb -h localhost -p 5432 -U youruser delivery_db

# run migration SQL (example file in migrations/0001_create_store_assets_and_versions.sql)
psql -h localhost -U youruser -d delivery_db -f ./server/migrations/0001_create_store_assets_and_versions.sql
```

If you use a migration tool (knex, prisma, flyway), run its commands instead.

## 4) Install server dependencies
```bash
cd server
npm install
```

## 5) Run server (development)
```bash
npm run dev
# or
node app.js
```

Server should listen on the port configured in `.env` (default 3000).

## 6) Admin panel (frontend)
Open a new terminal:
```bash
cd admin
npm install
npm run dev
```

Point admin to the backend API base URL (in environment or config).

## 7) Optional: run with Docker Compose (example)
You can create a `docker-compose.yml` that runs Postgres, Redis and the API service. Example (basic):
```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: delivery_db
    ports:
      - '5432:5432'
    volumes:
      - db-data:/var/lib/postgresql/data
  api:
    build: ./server
    env_file: .env
    ports:
      - '3000:3000'
    depends_on:
      - db

volumes:
  db-data:
```

## 8) Seed data (optional)
Add sample store, products and a test admin user. You can add SQL seed files or use a small script calling your endpoints.

## 9) Testing & Debugging
- Check server logs for errors (console or pm2 logs).  
- Verify CORS config if the admin can't reach the API.  
- For file uploads, check that S3 credentials are valid and `S3_PUBLIC_URL_BASE` is reachable.

## 10) Next steps
- Set up CloudFront for assets.  
- Configure production database and secrets manager.  
- Create CI pipeline (GitHub Actions) for build/test/deploy.

---
If you want, I can generate a ready-to-use `docker-compose.yml` and a simple seed script for the DB — tell me and I will add them to the package.
