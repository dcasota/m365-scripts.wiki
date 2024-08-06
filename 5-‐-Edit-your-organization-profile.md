Hint: DOES NOT WORK YET.

The organization profile can be edited in several ways.

By User Interface in Microsoft 365 Admin Center
-
1. Go to the Microsoft 365 admin center https://admin.microsoft.com
2. In the left-hand navigation pane, select the Show All ellipsis … icon to display all the navigation menu options.
3. In the left-hand navigation pane, select Settings and then select Org settings.
4. On the Org settings page, select the Organization profile tab.
5. On the Organization profile tab, the settings are segregated by group, such as Custom themes and Organization information. Select the appropriate group, make your edits, and then save the group. Repeat this process for each group of settings as needed.

![image](https://github.com/user-attachments/assets/1895accf-43f2-4e97-97d3-0c696860e70b)


By Azure Powershell
-
1. `connect-azaccount`  
2. Ensure that the `Az.resources` module is installed.
3. show the main properties by `get-az-adorganization`.
![image](https://github.com/user-attachments/assets/db8a1bef-f61b-4615-a048-1beaac95f26f)
4. List the same properties as in the user interface.
```
(get-azadorganization).DisplayName
(get-azadorganization).Street
(get-azadorganization).Apartment
(get-azadorganization).City
(get-azadorganization).State
(get-azadorganization).PostalCode
(get-azadorganization).CountryLetterCode
(get-azadorganization).BusinessPhone
(get-azadorganization).TechnicalNotificationMail
(get-azadorganization).PreferredLanguage
```

There is no `set-azadorganization` or `update-azadorganization` module. An update can be accomplished by using Microsoft Graph.

First, check that you have the right permissions to accomplish an update task, see https://learn.microsoft.com/en-us/graph/api/organization-update?view=graph-rest-1.0&tabs=powershell.

Change permissions e.g. using Microsoft Graph Explorer https://developer.microsoft.com/en-us/graph/graph-explorer.

Here a code snippet which updates the organization object.
```
install-module -name Az
connect-azaccount

$organizationId=(get-azadorganization).Id

install-module -name Microsoft.Graph
Import-Module Microsoft.Graph.Identity.DirectoryManagement

# Accept the api # SCOPE SEEMS NOT SUFFICIENT TO ALLOW A MODIFICATION OF PROPERTIES
Connect-MgGraph -Scopes "Organization.ReadWrite.All"

# From the parameters, you cannot change the businessPhone.
$params = @{
displayName = @("Your Display Name")
street = @("your Street and Number)
city = @("Your city")
state = @("your state")
postalCode = @("4000")
countryLetterCode = @("CH")
technicalNotificationMails = @("tech@yourdomain.com")
preferredLanguage = @("en")
}

Update-MgOrganization -OrganizationId $organizationId -BodyParameter $params
```



