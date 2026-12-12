# Agent instructions

## Local development and deployment policy

Before developing, starting a service, creating a worktree, or deploying on this Mac, read `/Users/y8n/README.md` and the relevant directory README under `/Users/y8n/workspace`, `/Users/y8n/worktrees`, or `/Users/y8n/opt`.

Development and Git source live in `workspace`; parallel Git worktrees live in `worktrees`; long-running self-hosted deployments live in `opt/<project>` using built/packaged artifacts only, without Git metadata or dependencies on development checkouts. Register all service components, ports, tunnels, startup methods, data, logs, and lifecycle in `/Users/y8n/opt/SERVICES.md` and the deployment project README. Existing nonconforming deployments require dependency-aware migration and verification, not an unplanned move or shutdown. Preserve product-specific safety and data-protection requirements. Do not commit machine-specific policy changes to public repositories without review.

