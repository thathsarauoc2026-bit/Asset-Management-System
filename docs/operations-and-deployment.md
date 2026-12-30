# Operations and Deployment

## Deployment safety

Production deployment is approval-gated. Before enabling the GitHub deployment workflow:

1. Confirm the production server is reachable over SSH.
2. Create a dedicated deployment account with minimum required privileges.
3. Configure a server-side backup script and test restoration.
4. Verify the Docker Compose project path and service names.
5. Confirm that the Compose project uses server-side environment files that are not stored in Git.
6. Configure GitHub Environment protection rules for `production`.
7. Test the workflow against a non-production environment first.

## Required GitHub Environment secrets

Configure these secrets under **Settings → Environments → production**:

| Secret | Purpose |
|---|---|
| `PROD_HOST` | Server hostname or public IP |
| `PROD_USER` | Dedicated SSH deployment user |
| `PROD_SSH_KEY` | Private SSH key for that user |
| `PROD_KNOWN_HOSTS` | Verified SSH host-key line |
| `PROD_DEPLOY_PATH` | Absolute path to the Compose project |
| `PROD_BACKUP_SCRIPT` | Absolute path to an executable server-side backup script |

Never commit these values to the repository.

## Important limitation

The workflow runs the configured backup script and then executes `docker compose pull` and `docker compose up -d --remove-orphans` in the configured server directory. It does not create or validate the backup script itself. The backup script must be independently implemented, tested and proven restorable before production deployment is enabled.

The workflow is intended only for a Compose project that is deliberately managed through this deployment process. Do not point it at a production Snipe-IT directory until the backup, rollback and change procedures have been reviewed and tested.
