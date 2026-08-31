# Azure MySQL Database Deployment Demo

A compact CI/CD demonstration that uses GitHub Actions to deploy an idempotent SQL schema change to an Azure Database for MySQL instance.

The project illustrates how database changes can be stored in version control and applied automatically whenever approved changes are pushed to the `main` branch.

## Project Overview

The workflow performs the following steps:

1. Detects a push to the `main` branch.
2. Starts an Ubuntu GitHub Actions runner.
3. Checks out the repository.
4. Installs the MySQL command-line client.
5. Connects securely to Azure MySQL using repository secrets.
6. Executes the SQL statements in `schema_changes_git.sql`.

Database credentials are not stored in the repository. They are supplied to the workflow through GitHub Actions secrets.

## Repository Structure

```text
database-deployment-demo/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── schema_changes_git.sql
└── README.md
```

| File | Purpose |
|---|---|
| `.github/workflows/ci-cd.yml` | Defines the automated GitHub Actions deployment workflow. |
| `schema_changes_git.sql` | Contains the idempotent Azure MySQL schema and sample-data changes. |
| `README.md` | Explains the project, configuration, and deployment process. |

## Technologies

- GitHub Actions
- Azure Database for MySQL
- MySQL command-line client
- SQL
- YAML
- Git and GitHub

## Prerequisites

To run this demonstration, you need:

- An Azure Database for MySQL instance.
- A database and administrative user with appropriate permissions.
- Network access from the GitHub-hosted runner to the Azure MySQL server.
- Permission to configure GitHub Actions secrets in the repository.

## Required GitHub Secrets

In the repository, navigate to:

**Settings → Secrets and variables → Actions → New repository secret**

Create the following secrets:

| Secret | Description |
|---|---|
| `DB_HOST` | Azure MySQL server hostname. |
| `DB_ADMIN_USER` | Database administrative username. |
| `DB_PASSWORD` | Database password. |
| `DB_NAME` | Target database name. |

Example values should not be committed to the repository. Never place an actual password or connection string directly in the workflow or SQL file.

## Deployment Workflow

The workflow is triggered by a push to the `main` branch:

```yaml
on:
  push:
    branches:
      - main
```

The deployment command connects to the target database using GitHub Actions secrets and executes the SQL file:

```bash
mysql -h "${DB_HOST}" \
  -u "${DB_ADMIN_USER}" \
  -p"${DB_PASSWORD}" \
  "${DB_NAME}" < schema_changes_git.sql
```

## Schema Change

The SQL script creates a demonstration table only when it does not already exist:

```sql
CREATE TABLE IF NOT EXISTS demo_ci_cd (
    id INT AUTO_INCREMENT PRIMARY KEY,
    note VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

It then inserts a sample record only when the table is empty. This makes the demonstration idempotent: running the workflow repeatedly should not recreate the table or continually add duplicate sample records.

## Running the Demonstration

1. Fork or clone the repository.
2. Configure the four required GitHub Actions secrets.
3. Confirm that the Azure MySQL firewall and networking configuration permit the required connection.
4. Commit an approved change to `schema_changes_git.sql`.
5. Push the commit to the `main` branch.
6. Open the repository’s **Actions** tab.
7. Select the **Database Deployment** workflow.
8. Review the deployment log and confirm that the job completed successfully.
9. Connect to the database and verify the deployed table or schema change.

## Verification

After a successful deployment, the following query can be used to verify the demonstration:

```sql
SELECT * FROM demo_ci_cd;
```

A successful first deployment should return a row containing:

```text
first deploy via GitHub Actions
```

## Security Considerations

This repository is an educational demonstration. A production database-deployment process should also include:

- A dedicated deployment account that follows least-privilege principles.
- Protected branches and required pull-request reviews.
- Environment-specific approval controls.
- Encrypted database connections.
- Schema validation and automated testing.
- Database backups and a documented recovery process.
- Audit logging and deployment monitoring.
- Separate development, testing, staging, and production environments.
- A formal migration tool such as Flyway or Liquibase for versioned changes and controlled rollbacks.

Do not use a broad administrative account for routine production deployments.

## Current Limitations

This demonstration intentionally uses a small SQL script and a single workflow. It does not currently provide:

- Versioned database migrations.
- Automated rollback.
- Separate deployment environments.
- Pull-request validation.
- Integration or smoke testing.
- Manual production approval.
- Deployment notifications.

These features would be appropriate next steps for extending the project.

## Learning Outcomes

This project demonstrates:

- Infrastructure and database changes stored as version-controlled artifacts.
- Automated database deployment with GitHub Actions.
- Secure credential handling with repository secrets.
- Idempotent SQL design.
- Basic CI/CD workflow structure.
- Operational considerations for reliable database change management.

## Author

**Benjamin Quito**

IT operations, software engineering, information systems, artificial intelligence, and technology education.

- [LinkedIn](https://www.linkedin.com/in/benjaminquito/)
- [GitHub](https://github.com/benjaminquito)
