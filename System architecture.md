# System Architecture

The PC Café network is divided into four main network areas:

- Guest Network — 192.168.0.0/27
- Reception VLAN 10 — 192.168.0.32/27
- Sales VLAN 20 — 192.168.0.64/27
- Back Office — 192.168.0.96/27

The PC_Cafe router connects the different network segments.

The Guest network connects through GigabitEthernet0/0 and uses gateway 192.168.0.1.

Reception uses VLAN 10 with gateway 192.168.0.33.

Sales uses VLAN 20 with gateway 192.168.0.65.

Back Office connects through GigabitEthernet0/2 and uses gateway 192.168.0.126.

The GUEST_RESTRICT ACL is applied inbound on GigabitEthernet0/0 to block Guest access to Reception, Sales, and Back Office.

SSH version 2 is used for secure management of the router and switches.

## Architecture Diagram

https://github.com/davila0609/SwagoogusJr/blob/main/docs/screenshots/7397557D-0BB5-461B-B343-1DBA606CB83E.png?raw=true
