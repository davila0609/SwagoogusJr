Secure Router and Switch Management

Issue

Issue #3 — Secure Router and Switch Management

Goal

The goal was to improve admin access to the PC Café network devices by using local administrator accounts and SSH instead of insecure remote access.

Devices Secured

* PC_Cafe router
* Ops_Switch
* Guest_Switch
* BackOffice_Switch

Router Configuration

The PC_Cafe router was configured with:

* Local administrator accounts
* Enable secret
* Domain name pc-cafe.local
* 1024-bit RSA keys
* SSH version 2
* Local authentication on VTY lines
* SSH-only remote access

VTY configuration:

line vty 0 4
 login local
 transport input ssh

SSH was successfully tested from a client PC.

Operations Switch

The Operations switch was configured with:

* Hostname: Ops_Switch
* Management VLAN: VLAN 10
* Management IP: 192.168.0.36/27
* Default gateway: 192.168.0.33
* SSH version 2
* Local administrator authentication
* SSH-only VTY access

Remote SSH login from the Reception PC was successfully tested.

Guest Switch

The Guest switch was configured with:

* Hostname: Guest_Switch
* Management interface: VLAN 1
* Management IP: 192.168.0.30/27
* Default gateway: 192.168.0.1
* SSH version 2
* Local administrator authentication
* SSH-only VTY access

The management interface was verified as up/up.

Back Office Switch

The Back Office switch was configured with:

* Hostname: BackOffice_Switch
* Management interface: VLAN 1
* Management IP: 192.168.0.125/27
* Default gateway: 192.168.0.126
* SSH version 2
* Local administrator authentication
* SSH-only VTY access

Remote SSH access was successfully tested from the Back Office network.

Security Improvement

Before this change, secure remote management was not fully configured.

After the changes:

* SSH version 2 was enabled
* RSA keys were generated
* Local administrator authentication was required
* Telnet was disabled by allowing only SSH on VTY lines
* Management IP addresses were configured
* Secure remote login was tested successfully

Verification

The following commands were used to verify the configuration:

show ip ssh
show ip interface brief
show running-config | section line vty
show running-config | include username

Result

Secure administrative access was successfully implemented on the PC Café router and switches.
