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
    class B critical;
```
- Used for enumeration of an AD-Object
```sh
..\PowerView.ps1
powershell -ep bypass
```
- `Get-NetUser` query AD user accounts and associated attribs. Enumerates users using ADSI/LDAP (AD service interfaces/lightweight-diraccess), SPN (service principle name) identification - identification of accounts vuln to kerberoasting
```sh
Get-NetUser -Username "jdoe"
Get-NetUser | Select-Object samaccountname, description
Get-NetUser -SPN | Select-Object samaccountname,spn #kerberoastable accounts
Get-NetUser -Preauthnotrequired #AS rep roastable potential
Get-NetUser | Select-Object givenname
```

-  Get Objects in AD
```sh
Get-Domain #cmdlet gets the domain of a particular queriable obj
Get-DomainController #gets the domain controller
(Get-DomainComputer -Identity "DC01").objectsid
Get-DomainSID #SID history injection? 
```
- Obj SID = Domain SID + RID
- We need domain sid to forge tickets
- ticket = sid + rid + ntlm hash
- exploiting sid history
- kerbtgt hash (required for golden ticket attack) stored in NTDS.dit database (not in memory)

### Weak point and privesc vector enum
```sh
Invoke-ACLScanner -ResolveGUIDs #ResolveGUIDs is crucial since Object-Perms like GenericAll are in cryptic-hex-like form
Find-LocalAdminAccess
```

### Core concepts
- `\\SERVER\SHARE\PIPE` and under the hood works RPC
- Any object has a security descriptor which has DACL (Discretionary ACL)
- An ACL is made of ACEs (Access Control Entry), each entry has Who-What-Inheritance spec


