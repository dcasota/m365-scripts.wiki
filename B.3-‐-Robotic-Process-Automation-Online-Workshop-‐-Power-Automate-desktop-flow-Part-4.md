This is mainly the content from https://learn.microsoft.com/en-us/training/modules/integrate-cloud-flows-online-workshop/optional-exercise-describe-design.

Select the + New Flow drop-down from the ribbon at the top of the page. From the drop-down, select Describe it to design it (preview).

![image](https://github.com/user-attachments/assets/1b49cb5a-efec-450d-a8f1-dc8fffd1698a)

If the Welcome pop-up dialog appears, select the X in the upper right corner to close out.   
Within the text box at the top of the page, enter When I receive an email with an attachment send a teams notification. Then hit Enter on your keyboard. 

![image](https://github.com/user-attachments/assets/fd8f5570-721f-4432-89b9-132360ba1b12)

Once the flow has loaded and you have checked to make sure it's the correct flow you would like to use, select Next. 

![image](https://github.com/user-attachments/assets/f8dac66a-58ef-4edc-b1bc-74d173e43732)

Check that you have the correct connection within the connected apps and services list, and then select Create flow. The connection should show as the same username that you used to sign in to Power Automate. Notice that to the right of the screen, you can also see a preview of the flow being created. 

I had an issue with Office 365 Outlook. The user account was correct but it always has been taxed as invalid connection. Logout/login didn't help.

I've checked the Power Platform security role of the user, but the user already is Power Automate AI Flows Application User and Basic User. Activating the user also didn't change anything.

![image](https://github.com/user-attachments/assets/d610f5d6-cc96-4988-b45c-d8877386925e)

![image](https://github.com/user-attachments/assets/0712d363-352e-4c18-877e-faac3a609873)

![image](https://github.com/user-attachments/assets/12348052-b53a-4aa3-b492-ea963076def7)

Accordingly to permissions, the flow will be able to process several tasks:

![image](https://github.com/user-attachments/assets/a8a42111-faf4-4985-a046-807ff7bd0036)

Also, the licenses - without AI builder - seems okay.

![image](https://github.com/user-attachments/assets/2b04b751-348b-4738-bc73-20fa949fe39e)

The issue seems a known issue, see
- https://community.powerplatform.com/forums/thread/details/?threadid=5a812fec-92d2-4da7-aa98-a13dd4107dd9
- https://community.powerplatform.com/forums/thread/details/?threadid=3928a2be-cbc1-4d5c-ab0a-ab2c52395605

Unfortunately I haven't found out a way to accomplish the tasks suggested.
