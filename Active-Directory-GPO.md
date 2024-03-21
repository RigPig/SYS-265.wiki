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

