# Deployment Plan

Rooted Hearths is designed to support affordable
self-hosting without mandatory paid subscriptions.

## Target Hardware

- Raspberry Pi 5
- 64-bit Raspberry Pi OS
- SSD storage
- Network connectivity
- Optional touchscreen display

## Planned Production Environment

- Angular production build
- ASP.NET Core application server
- PostgreSQL database
- Docker Compose
- Secure HTTPS access
- Private database networking
- Persistent media storage
- Encrypted backups

## Remote Access

Tailscale Funnel is a candidate for remote HTTPS access
without requiring each household member to connect
through a client VPN.

Final suitability, availability, security, and service
limitations must be verified before production use.

## Backup Strategy

- Automated encrypted database backups
- Configurable encrypted media backups
- Separate encryption key management
- Off-device backup storage
- Configurable retention
- Periodic restoration testing

## Digital Photo Frame

The Raspberry Pi may also support a lightweight
physical photo display.

The initial display will rotate authorized household
photographs and be controlled remotely through the PWA.

Touchscreen interactions may be introduced later.

## Deployment Status

Production deployment has not yet been completed.

Installation instructions, capacity requirements,
upgrade procedures, and disaster recovery documentation
will be finalized before version 1.0.