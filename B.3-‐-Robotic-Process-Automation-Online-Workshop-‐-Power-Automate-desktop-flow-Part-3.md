This is mainly the content from https://learn.microsoft.com/en-us/training/modules/integrate-cloud-flows-online-workshop.

First, select Solutions > import solution.

Select Browse. Select the InvoiceprocessingsolutionFirstLast_1_0_0_2.zip solution file located in the resources folder and then select Open. Select Next.

![image](https://github.com/user-attachments/assets/c7ec9d7f-df1d-4052-b36e-8d3eb9784897)

Select Import and then wait for the solution to be imported.

Select Create and then select the second option under Start from blank titled Instant cloud flow.

![image](https://github.com/user-attachments/assets/5eb4e85f-6286-4d96-8eeb-db6e6fd7cdeb)

This causes the Build an instant cloud flow dialogue box to pop up. Name the flow Manual trigger desktop flow to enter invoice then select Manually trigger a flow. Select Create.

![image](https://github.com/user-attachments/assets/ff1d96aa-c1de-4ff2-9a47-4c82fdb41536)

Add a step by selecting the + icon under the Manually trigger a flow action card.

![image](https://github.com/user-attachments/assets/22b18b5f-3bc1-4454-b05c-c16d9ddc0bdf)

Enter desktop flow in the search box and then select Run a flow built with Power Automate for desktop located under Desktop Flows.

Without a Premium license, the action is not selectable.

![image](https://github.com/user-attachments/assets/17ddefbc-676a-4658-be95-be29dc18b5dc)

In the Connection Name box, type My Computer. Select Connect with username and password from the Connect dropdown menu and then select the machine that you registered in the setup lab from the Machine or machine group dropdown menu.

![image](https://github.com/user-attachments/assets/5d146a57-3b51-479e-b4cf-3011d38bd150)

Provide your sign-in user and password information.

If you're uncertain of what to enter in the Domain and username field, you can use the Command Prompt window (open Windows Start menu, enter CMD, and then press the Enter key). Enter the whoami command and press the Enter key to locate the domain and username. Fill in the textbox with USERDOMAIN\USERNAME.

If this account isn't a domain account, then use the Set computer command to look for the computer name. Fill in the text with COMPUTERNAME\USERNAME.

To make sure that you have the correct sign-in credentials, try signing out of the computer and using the username/password combination to determine if you can successfully sign in to this computer.

The account that you plan to use must have local admin rights on your machine.

Select Create New.

After setting up the connection, you can always view and select your connection by selecting the Run a flow built with Power Automate for desktop action card and then selecting Change connection reference.

Note: You can also create new connections here if needed. You can do this by selecting Add New. This step is not necessary for this lesson.

Select Enter an invoice from the Desktop flow dropdown menu.

From the Run Mode dropdown menu, select Attended (runs when you're signed in). This mode runs the desktop flow while you're signed in to the same machine. Unattended mode is for running flows on server machines without users needing to sign in.

![image](https://github.com/user-attachments/assets/9cca0f6c-bb2e-4509-a871-cbf0d59dadcb)

Fill in the Amount, Contact, and Accountname boxes with the following sample input values (you're using static input values for now and will learn in the next labs how to use dynamic input values):

```
Amount - $200
Contact - b.friday@wingtipcups.com
Account name - WingTip Cups
```

![image](https://github.com/user-attachments/assets/0fea208f-8786-4692-b7ad-498aa6afd931)

Select Test in the upper-right corner of the screen.

From the Test Flow dialog, select Manually and then select Test.

![image](https://github.com/user-attachments/assets/ab7c63be-1271-432a-b450-862223e31c93)

Determine if the required connections are correctly configured. If a green check mark appears to the right of Desktop flows, then you're ready to continue. Select Continue.

![image](https://github.com/user-attachments/assets/38d2415a-28a0-46c2-a1ea-93460ae11505)

Select Run flow.

![image](https://github.com/user-attachments/assets/31c36411-5a35-4eeb-8cf6-df103e3805d1)

Select Done if your flow run started successfully.

Note: Don't interact with your device while testing.

Watch as your desktop flow is triggered from the cloud and runs on your desktop.

If there are connection issues, you get the following message.

![image](https://github.com/user-attachments/assets/9c4f5735-105b-4180-bf30-64deb10ea35f)


After your flow runs successfully, the run detail page will display.





