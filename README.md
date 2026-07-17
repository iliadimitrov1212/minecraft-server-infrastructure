# Minecraft Server Infrastructure

A self-hosted Paper Minecraft server running inside an Ubuntu Server virtual
machine.

This project focuses on Linux administration, systemd service management,
backups, networking, security, and infrastructure documentation.

## Current features

- Ubuntu Server virtual machine
- Paper Minecraft server
- Dedicated `minecraft` Linux account
- systemd service management
- Automatic startup support
- Automatic restart after server failure
- VirtualBox NAT adapter for internet access
- VirtualBox host-only adapter for private management
- UFW firewall configuration
- Compressed backup script
- Whitelist-based access
- Online Minecraft account verification

## Architecture

    Windows host
        |
        | VirtualBox host-only network
        |
    Ubuntu Server VM
        |
        +-- Paper Minecraft server
        +-- minecraft.service
        +-- backup script
        |
        | VirtualBox NAT
        |
    Internet access for updates and downloads

The server currently works locally from the Windows host.

External player access has not been configured yet. A future version may use
router port forwarding or a game-server tunnel such as Playit.

## Repository structure

    .
    ├── config/
    │   └── server.properties.example
    ├── docs/
    │   ├── backups.md
    │   ├── networking.md
    │   └── setup.md
    ├── scripts/
    │   └── minecraft-backup
    ├── systemd/
    │   └── minecraft.service
    ├── .gitignore
    └── README.md

## Security decisions

- Minecraft runs as a restricted Linux user rather than `root`.
- RCON is disabled.
- Online account verification remains enabled.
- Access is controlled with a whitelist.
- Worlds, logs, backups, JAR files, and player data are excluded from Git.

## Current project status

Completed:

- Ubuntu VM creation
- Java and Paper installation
- Dedicated Minecraft account
- systemd service
- Local Minecraft connection
- Initial backup script
- Infrastructure repository structure

Still to be completed or fully tested:

- Backup restoration test
- Automatic backup timer
- Monitoring
- Plugin installation
- External player access
- Custom Paper plugin development
