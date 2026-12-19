### What Is an IP Address?
  - An IP (Internet Protocol) address is like a mailing address for a device on a network.
    - IPv4 looks like four numbers separated by dots (e.g., 192.168.1.10), where each part is 0–255.
    - IPv6 is the much longer newer format (e.g., 2001:db8::1) built because we ran out of IPv4 addresses.
  - Public vs. Private IP:
    - A public IP is your home/office’s street address on the wider internet.
    - A private IP (like 192.168.x.x or 10.x.x.x) is used inside a local network (like room numbers inside a building).
---
### What Is Subnetting?
  - Subnetting is splitting one big network into smaller, separate neighborhoods (subnets).
     - Why? Organization, speed, and security—for example, keeping HR laptops, printers, and servers from talking to each other unnecessarily.
     - A subnet mask or CIDR notation (like /24) tells you which part of the address is the neighborhood (network) and which part is the house (host).
---
### Quick Example (/24 Neighborhood) :
  - Take 192.168.1.0/24:
    - Network ID: 192.168.1.0 (names the subnet)
    - Usable device IPs: 192.168.1.1 through 192.168.1.254 (254 devices)
    - Broadcast address: 192.168.1.255 (used to shout to everyone in that subnet)
