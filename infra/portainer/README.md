# Portainer

Docker container management UI.

## Requirements

| Resource | Minimum |
|----------|---------|
| RAM | 256 MB |
| Disk | 1 GB |

## First Time Setup

On first visit, Portainer prompts you to create an admin account. This must be done within a few minutes of startup — if the window expires, restart the container:

```bash
docker compose -f portainer/docker-compose.yml restart
```

## Notes

- Must be deployed before other services if you intend to manage stacks via the Portainer UI
- The `edge` Docker network must exist before deploying — the installer creates it automatically
- Data is persisted in the `portainer_data` Docker volume
