# Usage

## New-ExceedioADUser.ps1

Ensure that you have placed a file named New-ExceedioADUser.json in a folder. The structure of the file is as follows:

```
{
    "Company": "Dunder Mifflin",
    "Address": "1725 Slough Avenue, Suite 200",
    "City": "Scranton",
    "State": "PA",
    "Postal": "18501",
    "Country": "US",
    "OUPath": "OU=Users,OU=Business,DC=dundermifflin,DC=com",
    "UPNSuffix": "dundermifflin.com",
    "ADServer": "dc1.dundermifflin.com",
    "AzureADConnectServer": "dc1.dundermifflin.com",
    "UserFolderUNCPath": "\\\\dc1.dundermifflin.com\\Users",
    "DefaultGroups": [
        "Security Group 1",
        "Security Group 2"
    ]
}
```

Now open a PowerShell prompt in the same location as the .json file above and run the following:

```
Set-ExecutionPolicy Unrestricted -Scope Process
irm https://raw.githubusercontent.com/exceedio/powershell/master/New-ExceedioADUser.ps1 | Set-Content .\New-ExceedioADUser.ps1
.\New-ExceedioADUser.ps1
```

Answer the questions and verify that everything completes successfully.