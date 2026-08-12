### PowerView by PowerSploit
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

### Core concepts
- `\\SERVER\SHARE\PIPE` and under the hood works RPC
- Any object has a security descriptor which has DACL (Discretionary ACL)
- An ACL is made of ACEs (Access Control Entry), each entry has Who-What-Inheritance spec


