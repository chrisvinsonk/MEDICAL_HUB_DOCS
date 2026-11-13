# Deployment and Hosting Specification

## 1. Host assumptions

A Mac laptop is selected as the hosting category. The M3 MacBook Air 24 GB recommendation is provisional until explicitly confirmed. Verify:
- exact model and macOS version
- internal disk capacity and free space
- external SSD availability
- power adapter and battery condition
- Wi-Fi/router reliability
- always-on operation and sleep settings
- expected concurrent family usage

A laptop host is not a high-availability server. If it sleeps, powers off or loses connectivity, remote access is unavailable.

## 2. Container runtime

Evaluate Colima vs Docker Desktop on Apple Silicon. Choose one and document version, resource allocation, volume behaviour and startup. Pin container images. Use Docker Compose for a small number of containers.

## 3. Network

- Private ingress only.
- Tailnet access or equivalent.
- Do not expose Postgres or internal services to LAN/WAN.
- No router port forwarding.
- Browser uses HTTPS.
- Service-to-service traffic remains on private container network.

## 4. Persistent data

Suggested layout outside Git:
- PostgreSQL data volume.
- document originals root.
- document temp root.
- backup repository.
- secrets/config root.

Do not store medical documents inside container writable layers.

## 5. Startup and restart

- Container restart policies.
- Health checks and readiness.
- Start container runtime on login/boot as supported.
- Verify host restart recovery.
- Disable sleep while connected to power if acceptable.
- Alert on disk threshold and backup failure.

## 6. Backup and restore

Use a consistent PostgreSQL dump plus encrypted versioned backup of document storage. A tool such as Restic is a candidate. Store encryption key separately and document recovery. Test restoring to a clean directory and database.

## 7. Upgrade procedure

1. Review release notes and migrations.
2. Create verified backup.
3. Pull pinned service versions.
4. Run migration in controlled sequence.
5. Deploy services.
6. Run health and smoke tests.
7. Verify sample document and patient workflows.
8. Keep rollback procedure; do not roll back DB schema blindly after destructive migrations.
