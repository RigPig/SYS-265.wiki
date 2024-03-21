### Creating an OU via powershell 
`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=oliver,DC=local" -PassThru`

### Deleting an OU via powershell (and any issues)
Disable accidental deletion if applicable

`Get-ADOrganizationalUnit -Filter "Name -eq 'Test OU'" | Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false -PassThru`

Remove the OU

`Get-ADOrganizationalUnit -Filter "Name -eq 'Test OU'" | Remove-ADOrganizationalUnit -Recursive`

Moving Items to a new OU

` Move-ADObject -Identity "CN=kevin.botsaris,OU=Test OU,DC=oliver,DC=local" -TargetPath "OU=Software Deploy,DC=kevin,DC=local" -PassThru`

Change the specific parameters based on the item you are trying to move

### Searching the Event Log using Powershell

Powershell has cmdlets for parsing event logs, like:

`Get-EventLog, Get-WinEvent`
Get-EventLog gets events and event logs from local and remote computers. To get logs that use the Windows Event Log technology in Windows Vista and later Windows versions, use Get-WinEvent. There are many parameters that you can follow Get-EventLog with to narrow down the event logs you are searching for
![image](https://github.com/RigPig/SYS-265/assets/90580134/63965962-a784-47fd-85b2-2bb6be33934f)

