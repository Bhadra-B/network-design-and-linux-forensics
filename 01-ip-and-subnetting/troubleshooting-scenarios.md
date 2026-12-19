## Company Network & IP Troubleshooting Scenarios

---

## Scenario 1: IP Address Conflict
- **Symptom:** Two office laptops keep disconnecting and showing duplicate-IP warnings.
- **Cause:** Both devices were assigned `192.168.1.25` (one via static config, one via DHCP).
- **Fix:** Reserve static IPs outside the DHCP pool (or switch the laptop back to DHCP) and verify with a ping test.

---

## Scenario 2: Wrong Subnet Mask / CIDR Mismatch
- **Symptom:** An HR workstation can't reach the local gateway or the internet.
- **Cause:** Device is set to `192.168.10.50/24`, while the department subnet is `192.168.10.128/25` (gateway `192.168.10.129`).
- **Fix:** Update the IP/mask to a valid host in the `/25` range (`192.168.10.130`–`192.168.10.254`) with mask `255.255.255.128`.

---

## Scenario 3: Missing or Incorrect Default Gateway
- **Symptom:** A user can ping coworkers on the same floor, but `8.8.8.8` and websites time out.
- **Cause:** Default gateway is blank or pointing to a dead router IP.
- **Fix:** Set the default gateway to the active subnet router IP and re-test routing.

---

## Scenario 4: Public vs. Private IP Confusion
- **Symptom:** A branch office tries to route internal printer traffic over the public WAN interface.
- **Cause:** Incorrect routing/NAT rules or misconfigured interface addressing.
- **Fix:** Keep internal traffic on RFC1918 private ranges (`10.x.x.x`, `172.16.x.x`–`172.31.x.x`, `192.168.x.x`) and verify NAT only translates outbound internet traffic.
