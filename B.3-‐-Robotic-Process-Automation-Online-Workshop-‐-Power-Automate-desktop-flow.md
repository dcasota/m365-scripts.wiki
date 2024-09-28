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

