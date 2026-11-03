# Homemade Ad Blocker with Raspberry Pi

> A comprehensive guide to building a network-level ad blocker using a Raspberry Pi, Pi-hole, and Tailscale to block ads on all devices, anywhere.

This project explains how to deploy a DNS sinkhole (Pi-hole) at home and access it securely from anywhere using a Tailscale VPN. It ensures that devices on mobile data or public WiFi can still benefit from network-level ad blocking without draining battery or compromising privacy.

## Features

- **Network-Level Ad Blocking:** Blocks ads and trackers across all apps, not just web browsers.
- **Global Reach:** Uses Tailscale to enforce Pi-hole DNS on mobile devices and laptops regardless of physical location.
- **Aggressive Blocklists:** Integrated with optimized blocklists stopping over 7 million malicious and tracking domains.
- **Exit Node Routing:** Optionally routes all internet traffic through the home network for secure browsing on public WiFi.
- **MagicDNS Support:** Access local services using easy-to-remember hostnames instead of IP addresses.

## Architecture

A Raspberry Pi runs Pi-hole (port 53) and the Tailscale daemon. All devices (phones, laptops) connect to the Tailscale private network (tailnet). The Tailscale admin console is configured to override local DNS and force all tailnet devices to query the Raspberry Pi's Tailscale IP (`100.x.x.x`) for DNS resolution.

```mermaid
flowchart LR
    subgraph clients["Client devices"]
        laptop["Laptop<br/>Tailscale client"]
        phone["Phone on mobile data<br/>Tailscale client"]
        other["Other tailnet devices"]
    end

    subgraph tailnet["Tailscale tailnet (WireGuard)"]
        coord["Tailscale control plane<br/>Global nameserver: 100.x.x.x<br/>Override local DNS: enabled"]
    end

    subgraph home["Home network - Raspberry Pi"]
        tsd["tailscaled<br/>Tailscale IP 100.x.x.x"]
        pihole["Pi-hole<br/>DNS listener on port 53"]
        sink[["Sinkhole reply<br/>0.0.0.0 / ::"]]
    end

    upstream["Upstream DNS resolver"]
    internet["Internet"]

    laptop --> coord
    phone --> coord
    other --> coord
    coord --> tsd
    tsd --> pihole
    pihole -->|domain on blocklist| sink
    pihole -->|domain allowed| upstream
    upstream --> internet
    tsd -.->|optional: exit node<br/>all traffic via home| internet
```

### Traffic notes

| Item | Value |
| --- | --- |
| Client DNS server | Raspberry Pi Tailscale IP, for example `100.x.x.x` |
| Pi-hole DNS port | `53` (UDP and TCP) |
| Local DNS override | "Override local DNS" enabled in the Tailscale DNS settings |
| Optional exit node | Routes all client traffic through the home network, not only DNS |
| Upstream resolver | Any public resolver configured during Pi-hole setup |

The DNS query path is always `client -> tailnet -> Pi-hole`. The exit node path is separate: it tunnels general traffic, so it is optional and can be enabled per device.

## Tech Stack

- **Hardware:** Raspberry Pi (Debian 13 "Trixie")
- **DNS Server:** Pi-hole
- **VPN:** Tailscale (WireGuard)

## Getting Started

### Prerequisites

- A Raspberry Pi running Debian/Raspberry Pi OS.
- A free Tailscale account.
- Basic familiarity with SSH and Linux command line.

### Installation

1. **Install Pi-hole:**
   ```bash
   curl -sSL https://install.pi-hole.net | bash
   ```
2. **Install Tailscale:**
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```
3. **Configure Devices:**
   Install Tailscale on your mobile and laptop devices and join the same tailnet.
4. **Enforce DNS:**
   In the Tailscale admin console, set the Raspberry Pi's `100.x.x.x` IP as a Global Nameserver and enable "Override local DNS".

## Usage

- Devices connected to Tailscale will automatically drop ad requests into the sinkhole.
- You can access the Pi-hole admin interface remotely at `http://<raspberry-tailscale-ip>/admin`.
- Monitor logs in real-time on the Raspberry Pi: `tail -f /var/log/pihole/pihole.log`
- Dynamic ad and telemetry domains need regex rules: see [DNS Regex Rules](docs/DNS_REGEX_RULES.md).

## Resources

- [DNS Regex Rules](docs/DNS_REGEX_RULES.md): ready-to-use regex filters for dynamic ad, tracking and telemetry domains, with false positive warnings and test commands.
- [Roadmap](docs/ROADMAP.md): planned documentation work.
- [Release Notes v1.0.0](docs/RELEASE_NOTES_v1.0.0.md): scope of the first documentation release.

## License

This project is licensed under the MIT License.
