
# Server Setup

## Environment

The Minecraft server runs inside an Ubuntu Server virtual machine using
VirtualBox.

The virtual machine currently has:

- 4 virtual CPU cores
- 8 GB of RAM
- A dynamically allocated virtual disk
- Ubuntu Server
- Java
- Paper

## VirtualBox networking

The virtual machine uses two network adapters.

### NAT adapter

The NAT adapter gives Ubuntu outbound internet access.

It is used for:

- Ubuntu package updates
- Java installation
- Paper downloads
- Other outbound internet connections

### Host-only adapter

The host-only adapter creates a private network between the Windows host and
the Ubuntu virtual machine.

It is used for:

- SSH administration
- Local Minecraft connections
- Private communication between the host and VM

## Linux account

Minecraft runs under a dedicated account named `minecraft`.

The main directories are:

    /opt/minecraft/server
    /opt/minecraft/backups

Running the Java process as a dedicated account limits the permissions available
to Minecraft. It does not receive unrestricted root access.

## Service management

The Paper server is controlled through systemd.

Start the server:

    sudo systemctl start minecraft

Stop the server:

    sudo systemctl stop minecraft

Restart the server:

    sudo systemctl restart minecraft

Check its status:

    sudo systemctl status minecraft --no-pager

Watch live logs:

    sudo journalctl -u minecraft -f

Pressing Ctrl+C exits the log viewer without stopping Minecraft.

## Automatic startup

Enable Minecraft during system startup:

    sudo systemctl enable minecraft

Check whether it is enabled:

    systemctl is-enabled minecraft

Check whether it is currently running:

    systemctl is-active minecraft

## Minecraft configuration

The live Minecraft configuration is located at:

    /opt/minecraft/server/server.properties

The `server-ip` setting is intentionally left blank:

    server-ip=

This setting controls which local interface the server binds to. It is not where
a public IP address or tunnel address should be entered.
