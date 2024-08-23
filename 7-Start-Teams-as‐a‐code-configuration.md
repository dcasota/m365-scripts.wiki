

Install the new MS teams client app
--
March 27th 2024
The recipe to install the new Teams client automatically is described in https://learn.microsoft.com/en-us/microsoftteams/new-teams-vdi-requirements-deploy.

```
cd $HOME\Downloads
curl -Uri https://statics.teams.cdn.office.net/production-teamsprovision/lkg/teamsbootstrapper.exe -O teamsbootstrapper.exe
curl -Uri https://statics.teams.cdn.office.net/production-windows-x64/enterprise/webview2/lkg/MSTeams-x64.msix -O MSTeams-x64.msix
.\teamsbootstrapper.exe -p -o $HOME\Downloads\MSTeams-x64.msix
```

Useful weblinks:
- https://learn.microsoft.com/en-us/microsoftteams/new-teams-desktop-admin
- https://learn.microsoft.com/en-us/microsoftteams/new-teams-known-issues
- https://answers.microsoft.com/en-us/msteams/forum/all/new-teams-keeps-crashing-when-receiving-a/2dcffce6-d6f6-4dfd-96e6-ddea834d08b3
- https://answers.microsoft.com/en-us/msteams/forum/all/microsoft-teams-keeps-freezing/d0ea193f-9153-4c9f-8bce-4e124e3e1dff

# License
Since 2023, Teams is separated in Microsoft365. For lab purposes, I activated the Microsoft Teams Introductory Pricing.

![image](https://github.com/user-attachments/assets/2617e1e9-8a1b-4459-9a02-909882e79eb4)

Add a license to one user.

![image](https://github.com/user-attachments/assets/7e8adc3a-c62b-417f-836a-f8ad79265f53)

After a logout/login you find Teams in the Admin Center listing.

![image](https://github.com/user-attachments/assets/602ae3eb-c8be-4407-9db2-52b18a2d272c)

Without a license, the issue might occur "Internal calls to PLS Service have failed. We can't find the tenant region for -. Please try again later.", see https://learn.microsoft.com/en-us/answers/questions/1652292/unable-to-login-microsoft-teams-admin-center-and-a.

After the licensing it may take an hour until https://admin.teams.microsoft.com/dashboard is ready for use.

Create a MS teams team
--  
  Assuming that your sharepoint site is up and running, now create a MS Teams team.  

  ![Create a MS teams](https://user-images.githubusercontent.com/14890243/171348525-29147582-8545-485a-88a7-983eff8d484d.png)  

  The first time I've tried to create a MS teams team failed with error 403. That happens when the MS teams service is not configured on the account used. Go to teams.microsoft.com, login with the newly created user account you want to use for administrative purposes. Retry the team creation after a while again. This time, the team has been created.

   In addition in the backend, activities automatically have been triggered for the newly created tenant. With the programmatically created Microsoft teams team, a lot of exploration features are added.

Eligible for Microsoft Teams Exploratory license and Microsoft Power Automate free
--  
  On the licenses page, a Microsoft Teams Exploratory 100-users-license package has been added, as well as a Microsoft Power Automate Free 10000-users-license package. The user account created for administrative purposes has one sharepoint (Plan) license assigned, one Microsoft Teams Exploratory license assigned and one Microsoft Power Automate Free license assigned.  

![m365-licenses](https://user-images.githubusercontent.com/14890243/171364219-ec8e2151-3390-4857-92d9-571899c8af7b.png)

  On the Teams&groups page, not only the team object has been created, also, there is a new entry called "AllCompany" and a new entry called like the tenant name. The automated creation also tangled the older team objects and they are safely stored for 30 days in 'deleted groups'.  

![allCompanyteams](https://user-images.githubusercontent.com/14890243/171365178-e06e25f5-8bbe-4320-b19f-92b2d4f122fc.png)

  On the role assignments pgae, there are 70 Azure AD built-in roles and 13 Exchange roles listed. [Azure AD role template](https://github.com/dcasota/m365-scripts/files/8814405/azureaddirectoryroletemplate.txt) holds 89 roles.

  On the Resources page, the sites-page lists all sites with its external sharing setting.
  On the Resources page, the sub-page rooms&equipment obviously is empty. 'Add resource' allows to add a Room or Equipment as resource type.

Powershell with MicrosoftTeams
--
Microsoft offers a powershell module for MicrosoftTeams administration.

You can find the module on the powershellgallery.
```
find-module -name MicrosoftTeams

Version    Name                                Repository           Description                                         -------    ----                                ----------           -----------                                         
5.5.0      MicrosoftTeams                      PSGallery            Microsoft Teams cmdlets module for Windows Power... 
```

Install the module.
```
install-module -name MicrosoftTeams
```

In the lab environment, I do bypass the executionpolicy to import the module.
```
set-executionpolicy -policy bypass
import-module MicrosoftTeams
```

`connect-microsoftteams` opens the interactive login windows.
```
connect-microsoftteams

Account                              Environment Tenant                               TenantId
-------                              ----------- ------                               --------
dcasota@danielcasota.onmicrosoft.com AzureCloud  xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx xxxxxxxx-xxxx-xxxx-xxxx-xxxxx...
```


The module actually includes 533 commands.

```
get-command -module MicrosoftTeams
```

