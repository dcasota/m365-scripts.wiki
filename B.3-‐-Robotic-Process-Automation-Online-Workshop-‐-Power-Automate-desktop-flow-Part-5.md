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

Close the Power Automate Desktop designer window. 

Navigate to the Power Automate cloud flow portal at make.powerautomate.com and select More and choose Work Queues from the menu. Notice the 30 queued items for the Invoice work queue. 
