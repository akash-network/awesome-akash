# Redash V26

[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-Redash)


The original repo is here: https://github.com/getredash

[Redash](redash.io) is an open-source data visualization and dashboarding tool that allows users to connect to various data sources, create interactive dashboards, and build visualizations to analyze data. It provides a user-friendly interface for querying, visualizing, and sharing data insights within an organization. Redash can be used to create reports, charts, graphs, and dashboards to help businesses make data-driven decisions.

  
## Deploy

1. Open the template in Akash Console using the button above, or upload [`deploy.yaml`](deploy.yaml) as a custom SDL.
2. Run `openssl rand -hex 32` three times to generate a separate value for each placeholder.

   | Placeholder | Purpose |
   | --- | --- |
   | `CHANGE_ME_DB_PASSWORD` | PostgreSQL password. Use the same value in `POSTGRES_PASSWORD` and every `REDASH_DATABASE_URL`. |
   | `CHANGE_ME_COOKIE_SECRET` | Key used to sign Redash session cookies. |
   | `CHANGE_ME_SECRET_KEY` | Key used to encrypt sensitive Redash settings, including data source credentials. |

3. Replace every occurrence of each placeholder, then create the deployment and select a provider that offers persistent storage.
4. Open the public URI for the `redash` service in Akash Console. Once Redash starts, follow the setup screen to create the initial administrator account.

The web service initializes the database schema automatically on first startup. The scheduler and worker wait for the schema to be ready. No shell commands are needed after deployment.

## Services

| Service | Role |
| --- | --- |
| `redash` | Web UI and API, exposed through Akash ingress. |
| `scheduler` | Schedules queries and recurring jobs. |
| `worker` | Processes jobs from the standard Redash queues. |
| `postgres` | Stores application data on a 10 GiB persistent volume. |
| `redis` | Provides caching and queues for background jobs. |

PostgreSQL and Redis are available only to the Redash services inside the deployment. The template uses Akash ingress and requires no dedicated IP lease.

## Updates and backups

Keep the database password and both Redash secrets when updating the deployment. Back up PostgreSQL before upgrading, and keep a copy of the backup outside the deployment. Use the [Redash upgrade guide](https://redash.io/help/open-source/admin-guide/how-to-upgrade/) for releases that require schema migrations.

This SDL is designed for fresh installations. To move an existing deployment from the previous Redash 26 and PostgreSQL 16.10 template, plan a separate database migration and retain the existing Redash encryption key so stored data source credentials remain readable.

### Tutorials
[Redash YouTube channel](https://www.youtube.com/@redash1361/videos) demonstrating how to get started with queries and visualization (in Example used Redash v10).

### Example Queries

The following queries are made to answer questions defined in Akash Networks [Sig-Analytics PRD](https://github.com/akash-network/community/blob/main/sig-analytics/prd.md) using the Akash Console Database. More information on the database and schema can be found [here](https://github.com/akash-network/console).
