PC Café Network Access Control Implementation

Purpose

The goal of this change was to stop Guest network devices from reaching internal PC Café networks while keeping normal business traffic working.

Network Segments

* Guest: 192.168.0.0/27
* Reception: 192.168.0.32/27
* Sales: 192.168.0.64/27
* Back Office: 192.168.0.96/27

The Back Office router interface was corrected to:

192.168.0.126/27

Back Office PC:

* IP: 192.168.0.97
* Gateway: 192.168.0.126

Back Office printer:

* IP: 192.168.0.98
* Gateway: 192.168.0.126

ACL Configuration

An extended ACL named GUEST_RESTRICT was created:

10 deny ip 192.168.0.0 0.0.0.31 192.168.0.32 0.0.0.31
20 deny ip 192.168.0.0 0.0.0.31 192.168.0.64 0.0.0.31
30 deny ip 192.168.0.0 0.0.0.31 192.168.0.96 0.0.0.31
40 permit ip any any

The ACL was applied inbound on GigabitEthernet0/0, the Guest network interface.

Before the ACL

Before the ACL was applied, Guest PC1 could reach Back Office PC6 at 192.168.0.97.

Result: 4 replies, 0% packet loss.

This showed that Guest devices could reach protected internal systems.

After the ACL

Test	Result
Guest to Reception 192.168.0.34	Blocked
Guest to Sales 192.168.0.66	Blocked
Guest to Back Office 192.168.0.97	Blocked
Guest to Guest Gateway 192.168.0.1	Allowed
Reception to Sales 192.168.0.66	Allowed
Reception to Back Office 192.168.0.97	Allowed
Sales to Back Office 192.168.0.97	Allowed

ACL Verification

The router showed these match counters:

10 deny ip 192.168.0.0 0.0.0.31 192.168.0.32 0.0.0.31 (4 matches)
20 deny ip 192.168.0.0 0.0.0.31 192.168.0.64 0.0.0.31 (4 matches)
30 deny ip 192.168.0.0 0.0.0.31 192.168.0.96 0.0.0.31 (4 matches)
40 permit ip any any (4 matches)

These counters confirm that Guest traffic was blocked from the three protected internal networks while other traffic was still allowed.

Result

The ACL successfully isolated the Guest network from Reception, Sales, and Back Office resources without breaking required internal communication.

The configuration was saved with:

copy running-config startup-config
