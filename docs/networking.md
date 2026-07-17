
# Networking

## Current local network

The Minecraft virtual machine uses two VirtualBox network adapters.

## Host-only networking

The host-only adapter creates a private network between the Windows computer
and the Ubuntu virtual machine.

The current local Minecraft connection uses a private address in the
`192.168.56.0/24` network.

This private address can be used by the Windows host, but it cannot normally be
used by friends connecting from another house.

## NAT networking

The NAT adapter lets the Ubuntu virtual machine make outbound internet
connections.

It does not automatically make the Minecraft server reachable from the public
internet.

## Minecraft port

Minecraft listens on TCP port:

    25565

The Paper configuration uses:

    server-port=25565
    server-ip=

The `server-ip` value remains blank because it controls local interface binding.
It does not create or assign a public server address.

## External access

External access is not currently configured.

Possible future approaches include:

1. Router port forwarding.
2. A game-server tunnel such as Playit.
3. Hosting the server on a VPS or Minecraft hosting provider.

Because the server may move between different houses and routers, a tunnel may
be more convenient than reconfiguring port forwarding at every location.

The internal Minecraft world and Paper configuration do not need to change when
the external access method changes.
