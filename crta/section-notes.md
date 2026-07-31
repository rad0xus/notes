## Section 1.1 - What is Red Teaming
- Group of hackers to test organization infrastructure
- 3 groups of hackers including cyber, social and physical
- Emulation involves copying the APTs when threat-int warns about threat actor while simulation is mimicking them when there is no real attack
- "Leave no footprints behind"
- What is the difference between pentesting and red teaming?

## Section 1.2 - Red Team Attack Lifecycle
- OSINT: osintframework
- ACCESS: get remote access to the target machine
- PRIVESC: get rootperms or root-like perms / priv-groups access / admin access
- PERSISTENCE: reset pass and form backdoor
- LAT-MOV: internal phishing / attack remote services with help of recon data
- EVASION: hide in safe processes / impair defenses like disabling AV
- COLLECTION: enum within network, backup / clipboard data
- EXFILTRATE: automated network exfiltrate / physical exfiltration (pendrive)

## Section 1.3 - Red Team Infra
- C2 server: maintain comms with compromised systems 
- Payload server: hosting mal scripts, accessible from both attacker/victim machine
- Redirector server: reverse-proxy traffic to c2 server
- APT simulation/emulation
- Exploit: code to take adv of loophole/vuln
- DMZ/perimeter-net/screened-subnet: subnetwork exposing org external facing services to public/internet, add security to core LAN with strong firewalls between DMZs and internal org network
- TTPs: tactic is WHY/highlev overview, technique is HOW is the method to achieve tactic, procedure is EXACTLY HOW/step-by-step implementation of running processes
- Listener: waits for incom conns from target (nc -lvnp <port>)
- Exploitation: follows ONLY after detailed enum / sure-shot method to breach system by taking adv of vuln. eg RFI
- Payload: The stuff that happens after exploit/breach into system is done. eg rev-shell after RFI and connect back to listener
- Singles: do a specific task payload/windows/adduser
- Stager: delivery person to run immediately on victim and discard itself later using conn-back to attack-net and download larger payload. stager itself is very small
- Stage: larger payload that runs directly in-mem (avoiding disk-writes), exec operational capability (c2 beacon, meterpreter, mimikatz)
- Shell & RDP: non-gui/gui interaction with target

## Section 1.4 - Enterprise Env overview
- RBAC concepts applied in various types of servers
- Web server: apache/nginx, http(s) over TLS/SSL, certificates, encryption
- Mail server: SMTP + IMAP + POP3
- Database server: MySQL, mssql, Oracle-TNS
- Bastion Host: (jump server) configured to withstand attacks, hosts single application eg proxy server and other services limited to reduce threat. conn via SSH/RDP. once remote-conn est with bastion, it acts as jump-server to SSH/RDP with private subnets
- Automation Server: jenkins/teamcity/bamboo to automate building,testing,deploying
- Active Directory: manages resources of org (users,shares), provides access rules & relationship between resources, stores info about objects on network and makes available to users and admins. centralized mgmt of all virtual assets in org
- Forest: is a collection of domains sharing a common schema, GC, and transitive trusts.
- Domains are administrative boundaries housing security principals. 
- OUs are logical containers for GPO scoping and administrative delegation. 
- Groups are collections of security principals used to assign permissions and rights.


