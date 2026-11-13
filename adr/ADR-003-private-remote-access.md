# ADR-003: Private Remote Access

- Status: Proposed
- Decision: Use a private mesh VPN such as Tailscale for family remote access. Expose only an HTTPS application ingress to authorised tailnet devices/users.

## Rationale
Medical records should not require public internet exposure. Private VPN avoids router port forwarding and limits reachable services.

## Consequences
- Family members need VPN client onboarding.
- Device revocation is an operational requirement.
- Application authentication and patient-level authorisation remain mandatory.
- Browser camera access requires HTTPS secure context.
- VPN provider availability/licensing should be reviewed periodically.
