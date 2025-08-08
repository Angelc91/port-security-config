# Switch Port Security Configuration - Cisco Lab Project

This lab project demonstrates how to configure **port security** on a Cisco switch using Cisco Packet Tracer. The key tasks involve locking specific ports to known MAC addresses, setting violation modes, and disabling unused ports to enhance network security.

---

##  Objectives

- Configure port security on FastEthernet interfaces.
- Define and apply violation modes (`shutdown`, `restrict`).
- Disable unused switch ports (FastEthernet & GigabitEthernet).
- Secure access to prevent unauthorized devices from connecting.

---

##  Lab Setup

- **Platform:** Cisco Packet Tracer
- **Device:** Cisco 2960 Switch
- **Ports Used:** FastEthernet 0/1–0/2 (active), 0/5–0/24 (unused), GigabitEthernet 0/1–0/2 (unused)

---

##  Tasks and Commands

###  Task 1: Assign Specific MAC Addresses to Ports

#### FastEthernet 0/1
```bash
interface fastethernet 0/1
switchport port-security mac-address <MAC-ADDRESS>
FastEthernet 0/2
interface fastethernet 0/2
switchport port-security mac-address <MAC-ADDRES
FastEthernet 0/1 – Shutdown (Disables port on violation)
bash
Copy
Edit
interface fastethernet 0/1
switchport port-security violation shutdown
FastEthernet 0/2 – Restrict (Blocks traffic but keeps port active)
bash
Copy
Edit
interface fastethernet 0/2
switchport port-security violation restrict
📴 Task 3: Disable All Unused Ports
Disable FastEthernet Ports 0/5–24
bash
Copy
Edit
interface range fastethernet 0/5 - 24
shutdown
exit
Disable GigabitEthernet Ports 0/1–2
bash
Copy
Edit
interface range gigabitethernet 0/1 - 2
shutdown
✅ Expected Results
Ports 0/1 and 0/2 will accept traffic only from specified MAC addresses.

Port 0/1 shuts down if an unauthorized device is connected.

Port 0/2 restricts unauthorized access without fully disabling the port.

All unused ports are disabled, reducing vulnerability to rogue access.
