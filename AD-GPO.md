Create OU
New-ADOrganizationalUnit -name <Name>

Remove OU
Remove-ADOrganizationalUnit -identify <Name>

To let the management system to save shares on itself, first: (IN PS as ADMIN)
Add-WindowsFeature -Name FS-Resource-Manager

Then to add as administrator:
New-SmbShare -Name <ShareName> -Path "<LocalDirectoryToBeShared>"

To get a program to be run automatically for software:
Get a new group policy, and insert the file to be ran as "instanciated"


