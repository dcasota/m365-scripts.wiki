This is mainly the content from https://learn.microsoft.com/en-us/training/modules/integrate-cloud-flows-online-workshop/optional-exercise-work-queues.

Go to [Power Automate](https://make.powerautomate.com/) and sign in with your credentials. 

Within the navigation menu to the left of the screen, select More with the ellipses next to it. Then, select Work queues.

![image](https://github.com/user-attachments/assets/dfc499c2-1b1c-42b7-ad9b-9ba307ef22dc)

This takes the user to the work queues section. Select the + New work queue button or select the +New button at the top of the screen to create a new work queue. 

![image](https://github.com/user-attachments/assets/5bb16d2d-ac75-4c16-8023-becb3f5d6e8d)

In the New work queue panel, enter the following information: 

Work queue name: Invoices 

Then, select Create. 

![image](https://github.com/user-attachments/assets/42a99e1b-b4c6-4170-ac2d-b48be83c4801)

Ensure that you're on the right environment.

Select Invoice Processing Solution created in a previous lab.

![image](https://github.com/user-attachments/assets/47fe836a-aa8b-4bc7-b0b6-977b05f22580)

Select + New from the toolbar at the top. Then, select Automation and Desktop Flow to create a new desktop flow.

![image](https://github.com/user-attachments/assets/741a359b-17a9-4a5b-8972-e43ef3af9aed)

Name the flow Work Queue Item Load, then select Launch app. You're taken to a new tab in your browser and might need to sign into Power Automate Desktop if prompted. 

![image](https://github.com/user-attachments/assets/42af4538-aa0a-4357-b565-344274977355)

Once in the Power Automate Desktop designer, navigate to the Excel section and select the Launch Excel action to add as the first step of the workflow. 

![image](https://github.com/user-attachments/assets/1ea2f397-bc93-4448-9bb4-480740d1ead0)

In the Launch Excel action, select the Launch Excel parameter dropdown menu and change it to and open the following document. 
Change the Document path and select the file named Work Queue Vendor Invoice Items from the folder Lab #13 Excel file for Work Queues in the course materials. 
Select the toggles as shown here to turn off Make instance visible and turn on Open as ReadOnly, then select Save. 

![image](https://github.com/user-attachments/assets/4a4e0f9d-0829-4725-9fd6-d6699718448f)

From within the Excel actions area, select the Read from Excel worksheet action and add as the next step. 

![image](https://github.com/user-attachments/assets/eca05efa-d9d6-4fca-a179-59481192ed0c)

Select the dropdown menu in the Read from Excel worksheet action for Retrieve and select All available values from worksheet. Then, select Advanced and toggle First line of range contains column names to on. Lastly, select the variable produced and add Invoices to the name of the variable to display as ExcelDataInvoices. Press Save.

![image](https://github.com/user-attachments/assets/19dc95a1-4817-470c-b631-394c2a926c26)

Navigate to the Loops actions section and select the For Each loop action. 

![image](https://github.com/user-attachments/assets/b58b26e2-f8ad-4da1-9194-f3f8ececf5f9)

Select the variable icon to choose the ExcelDataInvoices variable to iterate over, then edit the name of the variable that the data is stored into to be CurrentInvoice and select Save. 

![image](https://github.com/user-attachments/assets/e11d28bd-b439-49c1-8734-e59148b4145e)

Navigate to the Work Queues section in the Action pane and select the Add work queue item action. Ensure to drag the action inside of the For Each loop. 

![image](https://github.com/user-attachments/assets/1c3a8a4f-e181-4dcf-8751-03d7297b3b80)

Within the dialog box, add the following information, then select Save. 

```
Work Queue: Invoices 
Status: Queued 
Priority: Normal 
Name: %CurrentInvoice['InvoiceItemID']% 
Input: 
Copy 
{ "AccountName": "%CurrentInvoice['AccountName']%", "ContactEmail": "%CurrentInvoice['ContactEmail']%", "Amount": "%CurrentInvoice['Amount']%" }
```

![image](https://github.com/user-attachments/assets/4dc75415-4bbd-4dbd-8b61-c39706410d50)

Navigate to the Excel section in the Actions pane and add the Close Excel action as the last step in the flow, outside of the For Each loop. You don't need to make any modifications to this action. Press save.

![image](https://github.com/user-attachments/assets/548d5269-9de5-4232-abcb-d1de43d86f8d)

Select the Save button and then select the Run button to run the workflow. 

Unfortunately this exercise finished with an inner exception issue "Bad Request - Error in query syntax"

![image](https://github.com/user-attachments/assets/c70712de-a7c0-4e1d-86b4-9a06597a64ee)

```
Microsoft.PowerPlatform.PowerAutomate.Desktop.Actions.SDK.ActionException: Fehler beim Hinzufügen eines Arbeitswarteschlangenelements zur Arbeitswarteschlange
   bei Microsoft.Flow.RPA.Desktop.Modules.WorkQueues.Actions.EnqueueWorkQueueItemAction.Execute(ActionContext context)
   bei Microsoft.Flow.RPA.Desktop.Robin.Engine.Execution.ActionRunner.Run(IActionStatement statement, Dictionary`2 inputArguments, Dictionary`2 outputArguments)
```

I tried it again, but this time inside the lab virtual machine with the English version of Windows Server 2025. It completed successfully.

Close the Power Automate Desktop designer window. 

Navigate to the Power Automate cloud flow portal at make.powerautomate.com and select More and choose Work Queues from the menu. Notice the 30 queued items for the Invoice work queue. 

![image](https://github.com/user-attachments/assets/69c029e1-b5f8-4326-a26f-b106054ca4b1)

Select the Invoice work queue, and notice the list of items, then choose See all to view the full list of items that are queued by the recently run workflow. 

![image](https://github.com/user-attachments/assets/b0cbd088-6f3a-46e7-a27e-7ec1c4c6b8bb)

## Task: Create the Work Queue Item Processor workflow 

Return back to Power Automate Desktop. 

~Select the ellipses for the Enter an Invoice flow created in an earlier lab and select Create a copy from the dropdown list.~  
Click on Enter an Invoice. Click on Save As. Rename the new flow to: Work Queue Item Processor

![image](https://github.com/user-attachments/assets/9eed57a4-ed87-4fed-9670-dd79a92e323c)

Select the new flow Work Queue Item Processor and select the pencil icon to edit it. 

Navigate to the Work Queues section in the Action pane and select the Process work queue items action. Insert this action after the Run Application step already included in the flow. 

Note : This should be the new action 2 in the workflow. Set Invoices work queue.

![image](https://github.com/user-attachments/assets/124ef163-0925-4060-94a6-0db879909dc2)

In the Actions pane, search for Json and select the Convert JSON to custom object action, making sure to add inside of the newly created Process work queue item loop. 

Select the variable icon {x} to choose the JSON value to convert. From the dropdown list, scroll down and select the expand arrow for WorkQueueItem, then select the .Value option. Click Select to add this to the parameter area.  

![image](https://github.com/user-attachments/assets/8c7112da-27c5-46ce-a1f8-dd241e72f041)

Once added, select Save.

![image](https://github.com/user-attachments/assets/64a80cc7-e8dd-4c7b-8a36-6b3b6f308a6a)

Select the Save button at the top of the window. 

Select the number 4 in the list of actions to add a Breakpoint to the flow. This Breakpoint stops the flow at the action it's added to, and allows users to view the details of the flow at that stage. 

![image](https://github.com/user-attachments/assets/780633f7-b2f6-461c-8834-0a305def931e)

Select the Save and Run buttons at the top of the window. 

Double-click on the JsonAsCustomObject variable from the Flow variables area in the Variables pane to view the output details from the flow that is running. 

![image](https://github.com/user-attachments/assets/e12f223d-aaa6-4581-9f71-2aec4051af5f)

Notice the data that was parsed from the JSON that can now be used as Name/ Value pairs. Select Close to close out of the window. 

![image](https://github.com/user-attachments/assets/deafdded-5f0f-49f4-acc7-5fd5812084a9)

Select the Stop button at the top of the designer window. 

Within the Work Queues section in the Action pane, select the Update work queue item action and drag into the list of actions after the Convert JSON to custom object step inside the for loop. 
Add the Processing result: Success into the dialog box for Update work queue item and select Save.

![image](https://github.com/user-attachments/assets/89e41abf-a93a-4b15-a293-61a67501db0a)

Select the Save and Run buttons at the top of the window. 

Return to the Power Automate web browser at the Invoice Work Queue previously visited. Refresh the browser tab and select See all. 

Scroll down to the bottom of the list and notice the item that processed during the previous desktop flow run. 

![image](https://github.com/user-attachments/assets/fe7e7ec7-dc9d-4156-920c-5239014f134c)

Return back to the desktop flow designer and select the Stop button at the top of the window. 

Holding down the Ctrl key on your keyboard, select all of the actions from the original Enter an Invoice desktop flow then, drag all of those steps into the Process work queue items loop, between the Convert JSON to custom object and Update work queue item actions. 

![image](https://github.com/user-attachments/assets/d4699e47-1df3-4548-9ba6-c46cea4fbcff)

Edit the three steps that Populate text field in window and remove the previously used Input variable to replace the Text to fill in with a value from the parsed JSON stored in the JsonAsCustomObject variable. 

Use the following to replace the Text to fill in for each action: 

```
Account Textbox: %JsonAsCustomObject['AccountName']% 
Contact Textbox: %JsonAsCustomObject['ContactEmail']% 
Amount Textbox: %JsonAsCustomObject['Amount']% 
```

![image](https://github.com/user-attachments/assets/181c6137-3f86-4080-9893-5fbc9031e46e)

If there's a Breakpoint on line 16, remove it. Select Save and Run one final time to see all of the work queue items processed by this flow. 

![image](https://github.com/user-attachments/assets/f7ed2b4d-3da9-42a2-baae-6a6ac4e02b24)

Return to the Power Automate cloud portal and notice the completed work queue item runs in the Invoice work queue. 

![image](https://github.com/user-attachments/assets/7d767b60-e537-42b5-a81a-795a1aee611a)


# Exercise - Use an Outlook email to trigger a desktop flow and pass input

This is mainly the content from https://learn.microsoft.com/en-us/training/modules/outlook-flows-online-workshop/exercise-outlook-trigger-flow.

Select Create from the navigation pane and then select Automated cloud flow.

![image](https://github.com/user-attachments/assets/5c7d2f68-60bd-44f8-a395-e3da9c8ebb11)

Enter Use Outlook email to trigger Desktop flow in the Flow name field. Search for and select When a new email arrives (V3) - Office 365 Outlook as the trigger event and then select the Create button.

![image](https://github.com/user-attachments/assets/b440fde1-2d18-46cc-991b-828b9f4d1e14)

In the When a new email arrives (V3) trigger card, I selected change connection.

![image](https://github.com/user-attachments/assets/9fafc93d-895a-45c5-93df-c5ab0149db4e)

Unfortunately, even with a new login attempt, it did not work.

![image](https://github.com/user-attachments/assets/f0e17328-75ca-4349-b366-d52c3734546a)

I canceled the create attempt, and selected the connections panel. All connection entries are displayed as connected.

![image](https://github.com/user-attachments/assets/319b3631-8fea-42d3-adad-23f64a82cfe4)

I deleted all connection entries, logged out, and rebootet the virtual machine.

I logged-in on the virtual machine with an user account which has local administrative privileges.

After having started Microsoft edge, and browsed to make.powerautomate.com, I logged-in using the account I used in the previous attempt.

This information window is new.

![image](https://github.com/user-attachments/assets/ecf9be02-2459-4d28-9cba-d5a68136d79b)

The redirection went to the profile page, so I switched to make.powerautomate.com manually, and logged-in again.

The connection entries panel is empty.

![image](https://github.com/user-attachments/assets/dd606711-d16f-47c0-8cfc-4239c8f84e3a)

Now I restarted the procedure from above to create an automated cloud flow.

Again, right after Create, the connection is displayed as invalid. The creation process automatically added a connection Office 365 Outlook, but that one isn't eligible.

![image](https://github.com/user-attachments/assets/e362e352-24b6-4a83-a5e9-b91c4e53b07b)

Because of this and for the moment with lack of ideas how to fix this, I wasn't able to finish the exercise.