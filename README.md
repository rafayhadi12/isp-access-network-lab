# ISP Access Network Lab

A hands-on lab that builds the core of an ISP-style access network: subscriber authentication, IP assignment, speed packages and NAT, connected to a real customer router.

## Architecture

    Customer Router (Tenda N301, PPPoE client)
            |  Ethernet
            v
    ISP Core (MikroTik CHR in VirtualBox, PPPoE server)
            |  NAT
            v
    Upstream connection

## Features

- PPPoE server with per-subscriber credentials
- IP pool and per-package rate limits (PPP profiles)
- Dynamic simple queues created automatically on login
- NAT masquerade and DNS for subscribers
- Active session monitoring
- Bridged adapter linking the VM to physical hardware

## Stack

- VirtualBox
- MikroTik RouterOS (CHR 7.x)
- Tenda N301 (customer router)

## Setup (summary)

1. Create the CHR VM with two adapters: NAT (upstream) and Bridged (customer side).
2. Configure the IP pool, PPP profile and PPPoE server.
3. Add subscriber secrets and a NAT rule.
4. Set the customer router's WAN type to PPPoE and enter the subscriber credentials.
5. Verify with `/ppp active print`.

### Core configuration (sanitized)

    /ip pool add name=pppoe-pool ranges=10.10.10.10-10.10.10.250
    /ppp profile add name=home-5m local-address=10.10.10.1 remote-address=pppoe-pool rate-limit=1M/1M dns-server=8.8.8.8
    /ppp secret add name=customer1 password=<password> service=pppoe profile=home-5m
    /interface pppoe-server server add service-name=MyISP interface=<customer-side-interface> default-profile=home-5m disabled=no
    /ip firewall nat add chain=srcnat out-interface=<upstream-interface> action=masquerade

## Verification

- `/ppp active print` shows the customer router session with its MAC address as Caller-ID.
- `/queue simple print` shows a dynamic queue created on login.
- A bandwidth test on a 512 kbps plan measured about 492 kbps upload, confirming the limit is enforced.

## What I learned

- How authentication, IP assignment and QoS fit together in an access network
- Why clean shutdowns and snapshots matter when a lab depends on its configuration
- Reading router logs beats guessing when a session fails to connect

## Roadmap

- Billing and expiry
- Monitoring (LibreNMS or Zabbix)
- Security hardening: firewall rules, brute-force protection, logging
- Multiple customers and package tiers

## License

MIT
