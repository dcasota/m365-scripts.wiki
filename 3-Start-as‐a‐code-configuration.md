With the first Sharepoint (Plan 1) setup, it is important to understand, that the default setup does include multiple configuration parts beginning with Azure Active Directory. Configuring the newly created Sharepoint site can be automated using powershell, but you must be aware where to begin with.

Open a Terminal(Administrator) console window.

Run the following commands.
```
cd $env:userprofile/downloads
Invoke-Webrequest -Uri https://github.com/PowerShell/PowerShell/releases/download/v7.4.4/PowerShell-7.4.4-win-x64.msi -Outfile PowerShell-7.4.4-win-x64.msi
.\PowerShell-7.4.4-win-x64.msi
```
Click through the installation wizard, select 'Launch Powershell' and close the Terminal(Administrator) console window.

In the launched powershell 7 window, we install the Azure Powershell module first.

```
install-module -Name Az.Tools.Installer
Install-AzModule
```

Login with the first user account created for the Sharepoint (Plan1).

```
connect-azaccount
```
On the interactive window, choose Azure work or school account. Enter username and password.

With `get-azcontext` and `get-aztenant` you can show up some information.

![image](https://github.com/user-attachments/assets/d18e5a70-cb81-40a9-8460-2caab6b85a83)

![image](https://github.com/user-attachments/assets/8477abd3-0dd7-49fa-819b-206d121a2357)



In comparison, login on `portal.azure.com` with the same user account. Go to Microsoft Entra ID.

![image](https://github.com/user-attachments/assets/4f351560-8e5b-4fb8-a514-ce792509bf67)

The name of the first user account, is used as tenant name, too. To change this, run the following command.

On the settings tab, the tenant name, notification language and contact information can be changed and configured.

![image](https://github.com/user-attachments/assets/b9741c19-0bfd-428d-afbf-582146c1245e)

The first user account is Global Administrator, but it does not explicitly have the right to administer all Azure subscriptions in this tenant.