This is mainly the contents from https://learn.microsoft.com/en-us/training/modules/create-first-desktop-flow-online-workshop/exercise-create-flow.

1. Login in to you virtual machine where the lab files has been saved.
   Open a new web browser and then go to https://powerautomate.microsoft.com/. Sign in with your test account, the same one that you used in the previous labs.

2. Double check that you the development environment is set.

![image](https://github.com/user-attachments/assets/313b8daf-9da5-4cea-8a15-e44c4a5983ff)

3. Select Solutions from the left menu and then select the + New solution option in the upper part of the screen.
   Name the new solution e.g. as Invoice processing solution. Select CDS Default Publisher from the Publisher dropdown menu and then select Create.

![image](https://github.com/user-attachments/assets/84748b17-fa43-4065-a338-0b12c675e896)

4. Wait for the solution to be created. You should automatically be taken to the solution that you created when it finishes.
   At the top of the screen, select the + New dropdown menu.
   From the + New dropdown menu, select Automation > Desktop flow.

![image](https://github.com/user-attachments/assets/d7ff5ca1-99af-46e4-94c4-e9e335c73913)

5. In the Build a desktop flow dialog, in the Flow name box, name the new flow as Enter an invoice. Then, select the Launch app button in the lower right of the dialog.

![image](https://github.com/user-attachments/assets/f3690af4-5822-4c4d-b24e-f337de829a39)

6. If you're presented with a dialog that wants to open Power Automate, select the Always allow checkbox and then select Open Power Automate to open the Power Automate for desktop app.

![image](https://github.com/user-attachments/assets/d774e528-02a7-461e-965d-1071be044e87)

7. When you're in the Power Automate for desktop app designer, in the search bar in the Actions pane, enter run application and then double-click the Run application action.

![image](https://github.com/user-attachments/assets/d25bf0e2-eb41-4f0f-a83d-f2fa579d6096)

8. Within the Run application dialog, for the application path parameter, go to and select the location path of the Contoso Invoicing app under Application path. (This action opens the Contoso Invoicing app when you're running your flow). Usually, you can find this parameter under C:\Program Files (x86)\Contoso, Inc\Contoso Invoicing\LegacyInvoicingApp.exe; however, the path might be different on your computer.
Select the Save button in the lower-right corner of the dialog.

![image](https://github.com/user-attachments/assets/785e0aa7-59b1-4439-b0ba-9d47ae31cecb)

9. Now you have one action in your flow that opens the Contoso Invoicing app. You can select the Run button to quickly test your flow. Minimize the Contoso Invoicing app manually and then select Recorder.

![image](https://github.com/user-attachments/assets/81bacf83-18af-4a1c-80c2-15ec3df79e75)

10. Reopen the Contoso Invoicing app and then select the Record button from the Recorder dialog. In the Contoso Invoicing application, select Invoices from the left menu.

![image](https://github.com/user-attachments/assets/f28d5791-3616-4a71-9a5e-acc1065c257e)

11. Create a new record by selecting the New record icon from the ribbon in the upper left of the screen.

    Use these sample values to complete the recording (you can also use any arbitrary values):
    ```
    Date - Current date
    Account - WingTip Cups
    Contact - b.friday@wingtipcups.com
    Amount - 00
    Status - Invoiced
    ```

    Select the Save icon from the ribbon in the upper left of the screen to keep your changes.

    Select the Done button at the bottom of the Recorder and then close the Contoso Invoicing app.

![image](https://github.com/user-attachments/assets/c1d56c46-0d52-474c-900a-74a38b53e04e)

12. Within the Power Automate for desktop app, you can view the recorded script of each step.

![image](https://github.com/user-attachments/assets/06e43d70-9874-4b13-8c93-6df6bc1ac785)

This sort of UI interaction is very old tecnique. I remember the days of AutoIT, where the same approach of data scraping has been achieved.
The cleanup process right after the script creation before stepping ahead is important.
For instance, instead of simply starting the application, check if the application is already starting.
Also, check in which micro-flow the script step is, by reading the value of a field before entering it.
Use a safe-fail approach to make the script more robust.

For example, the content in https://learn.microsoft.com/en-us/training/modules/create-first-desktop-flow-online-workshop/exercise-create-flow shopws up ten steps. In the script recorded I got 12 steps.
    
Step 1 is the run application, and then, the steps recorded.

![image](https://github.com/user-attachments/assets/3185cf5c-fe2e-4716-ab94-884ce9ef7a8f)

Select the Save icon in the upper part of the screen to save the desktop flow. 

After having mastered your data, save the flow.

Finish the Power Automate application.

For solution comparison purposes, import the solution as described in https://learn.microsoft.com/en-us/training/modules/use-input-output-online-workshop/exercise-import . The lab zip package contains a reference solution which can be imported.

![image](https://github.com/user-attachments/assets/0eb97ff8-890b-4de5-81cb-985c869246ce)

After the import, click on the solution on the listing.

![image](https://github.com/user-attachments/assets/1daa34a3-db8b-4eae-b051-e9ae4193c8e0)
