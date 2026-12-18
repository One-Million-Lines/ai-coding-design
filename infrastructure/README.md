# Infrastructure

A Git repository is mandatory from day one. Keep the source, specs, migrations and infrastructure config in it.

- Host the repo on [GitHub](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), [GitLab](https://docs.gitlab.com/) or [Bitbucket](https://support.atlassian.com/bitbucket-cloud/). Use branches and pull requests.
- Automate builds, tests and deployments with [GitHub Actions](https://docs.github.com/en/actions) or your Git provider's CI/CD.
- Document one command to start local services. Use containers where useful. Match staging to production versions.
- Give the agent provider CLIs or Git integrations to configure deployments and inspect logs. Use scoped credentials.

## Managed platforms

- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) - Static websites and documentation.
- [Vercel](https://vercel.com/docs), [Netlify](https://docs.netlify.com/) - Deploy web apps from Git. Run frontend builds and serverless functions.
- [Cloudflare Workers](https://developers.cloudflare.com/workers/) and [Pages](https://developers.cloudflare.com/pages/) - Web hosting and serverless code on the edge.
- [Supabase](https://supabase.com/docs) - Managed PostgreSQL, authentication, APIs, file storage, realtime and edge functions.
- [Firebase](https://firebase.google.com/docs/build) - Firestore, authentication, storage and cloud functions. [Appwrite](https://appwrite.io/docs) offers similar backend services.
- [Render](https://render.com/docs/service-types), [Railway](https://docs.railway.com/), [Fly.io](https://docs.fly.io/) - Host APIs, application servers, containers and background jobs.
- [Neon](https://neon.com/docs) - Managed PostgreSQL. [MongoDB Atlas](https://www.mongodb.com/docs/atlas/) - Managed document database.

Use PostgreSQL or MySQL for relational data. SQLite works for small local apps. MongoDB and Firestore store documents. Add Redis for caching, object storage like S3 or [R2](https://developers.cloudflare.com/r2/) for files, and queues for background jobs when needed.

## Common clouds

- [AWS](https://aws.amazon.com/products/) - EC2 or ECS for compute, RDS for SQL databases and S3 for files.
- [Azure](https://azure.microsoft.com/en-us/products/) - Virtual Machines or App Service, Azure Database for PostgreSQL and Blob Storage.
- [Google Cloud](https://cloud.google.com/products) - Compute Engine or Cloud Run, Cloud SQL and Cloud Storage.
- [Oracle Cloud](https://www.oracle.com/cloud/) - OCI Compute, managed databases and Object Storage.

Clouds also provide networks, firewalls, identity, monitoring and infrastructure automation.

## Classic servers

Rent a Linux virtual private server (VPS) or dedicated server from [Hetzner](https://www.hetzner.com/cloud/), [DigitalOcean](https://docs.digitalocean.com/products/droplets/) or [OVHcloud](https://www.ovhcloud.com/en/vps/).

```text
Git repo -> CI/CD -> Linux server
Browser -> HTTPS -> Nginx/Caddy -> App -> Private DB
```

Run the app with Docker Compose or systemd. Keep PostgreSQL or MySQL on the same host, a private server or a managed database. Manage server patches, firewall rules and monitoring. Plan and test database backups.

## Example stacks

- Static site - GitHub + GitHub Pages.
- Full-stack web app - GitHub + Vercel + Supabase.
- API and workers - GitHub + Render + Neon.
- Cloud app - GitHub + Google Cloud Run + Cloud SQL + Cloud Storage.
- Classic app - GitHub + Linux VPS + Docker + PostgreSQL.

## What to check

- Check hosting limits, supported runtimes, background jobs and persistent storage.
- Estimate costs at normal and peak traffic. Set budget alerts. Check regions and export options.
- Set limits for downtime and data loss. Time a full restore in an isolated environment.
- Verify repo, hosting and domain ownership. Check secrets and private database access.

## Example prompts

- "Compare Vercel + Supabase, a managed app host and a Linux VPS for my project. Include cost, limits and maintenance."
- "Trace a Git push to a running release. Include environment variables, DNS, TLS, database migrations and rollback."
- "Find assumptions about local disk, long-running processes and database connections that could break on this platform."
