## Office Network Design Rationale

A segmented IPv4 network design for a small multi-department office using the private range `192.168.10.0/24`, split into smaller subnets to keep traffic organized, reduce broadcast noise, and improve security.

---

## 1. Department Requirements & Subnet Allocation

| Department / Zone | VLAN | Subnet (CIDR) | Subnet Mask | Default Gateway | Usable IP Range |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HR & Admin** | VLAN 10 | `192.168.10.0/26` | `255.255.255.192` | `192.168.10.1` | `192.168.10.2` – `192.168.10.62` |
| **Developers / IT** | VLAN 20 | `192.168.10.64/26` | `255.255.255.192` | `192.168.10.65` | `192.168.10.66` – `192.168.10.126` |
| **Reception & Guest Wi-Fi** | VLAN 30 | `192.168.10.128/26` | `255.255.255.192` | `192.168.10.129` | `192.168.10.130` – `192.168.10.190` |
| **Printers & Servers** | VLAN 40 | `192.168.10.192/26` | `255.255.255.192` | `192.168.10.193` | `192.168.10.194` – `192.168.10.254` |

---

## 2. Why This Network Is Segmented

- **Security Isolation:** Guest Wi-Fi (`VLAN 30`) is separated from HR (`VLAN 10`) and Developers (`VLAN 20`) so visitors cannot access internal files or devices.
- **Controlled Access to Servers:** Printers and internal servers sit in their own zone (`VLAN 40`) so firewall rules can allow only authorized departments to reach them.
- **Room for Growth:** Each `/26` subnet supports up to **62 usable devices** (61 after the gateway), leaving plenty of space for new hires, phones, or workstations.
- **Cleaner Troubleshooting:** If one department hits a broadcast storm or DHCP issue, the problem stays contained inside that subnet instead of taking down the whole office.

---

## 3. Basic Security & Addressing Rules

- **Static IPs for Infrastructure:** The router/gateway, printers, and servers use static IPs (or DHCP reservations) so their addresses never change.
- **DHCP for User Devices:** Employee laptops and guest devices receive dynamic IPs from each VLAN's DHCP pool to avoid manual IP conflicts.
- **Least Privilege Routing:**
  - `VLAN 30` (Guest) → Internet access **only** (blocked from all internal VLANs).
  - `VLAN 10` (HR) & `VLAN 20` (Dev/IT) → Internet + allowed access to `VLAN 40` (Printers/Servers).
  
