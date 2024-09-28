In September 2024, Microsoft published a free 8 hour virtual workshop called Automation in a Day.   
It is also published as learning course https://learn.microsoft.com/en-us/training/paths/robotic-process-automation-online-workshop

The goal of the lab is to stage an invoice processing for a virtual company, the Contoso Coffee shop.

![image](https://github.com/user-attachments/assets/eb6ffea4-1e16-466b-a6ac-dcd59f06b0a5)

I left the virtual workshop with more than 45 attendees after 1.5 hours because I wasn't prepared well for accomplishing the course target.

Later on the day, I decided to retry the course myself using the learning course material. This blog entry contains all my notes.

From a learning perspective, the course is also part to prepare for the Microsoft Certified Power Automate RPA Developer Associate exam, see https://learn.microsoft.com/en-us/credentials/certifications/power-automate-rpa-developer-associate/?source=recommendations&practice-assessment-type=certification.

## Prerequisites

It is to be said that you need a fully functional Microsoft365 homelab. Unfortunately actually Microsoft does not offer a yearly subscription with an all-in-one sku for a full Microsoft365 homelab without the need to activate/cancel a bunch of trials.

Check the readiness of your homelab. Open the following webportals as they will be needed during the course.
- https://admin.microsoft.com/Adminportal
- https://admin.powerplatform.microsoft.com/environments
- https://make.powerautomate.com/environments
- https://app.powerbi.com/

The course outlines following prerequisites:
- Power Automate per user with attended RPA plan trial
- Power Apps trial
- Exchange mailbox
- optional for unattended desktop flows: Intune trial
- [Files for completing exercises](https://aka.ms/AutomationIADStudent). This also includes optional labs in PDF format.

## Local Powerautomate environment
As a local Power Automate environment, I'm using VMware Workstation 17.5 and a Windows Server 2025 virtual machine.

See https://learn.microsoft.com/en-us/power-automate/desktop-flows/requirements, Windows Server 2025 isn't explicitly mentioned, but the server release works flawlessly and supports cloud workflows as well. The ISO can be obtained on https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewserver.

VMware Workstation 17.x has had the issue, that it behaves slow on Windows 11.
Simply fix it, see https://community.broadcom.com/vmware-cloud-foundation/discussion/vmware-17-pro-very-slow-on-windows-11-22h2

Inside the virtual machine, download and extract https://aka.ms/AutomationIADStudent.

![image](https://github.com/user-attachments/assets/4e7512a9-dcaf-483b-a685-4d7d92cef9e2)

Have a look to the Instruction Deck pdf inside of the lab directory. It starts with all necessary information what's needed.

![image](https://github.com/user-attachments/assets/a4dd567c-cb31-4b72-b07f-668b51818596)

## Get Power Apps Developer Plan

See https://learn.microsoft.com/en-us/training/modules/install-required-software-online-workshop/developer-plan

After having logged-in to https://make.powerapps.com/environments, usually I change the language to English.

![image](https://github.com/user-attachments/assets/4f0f9018-b8d9-450e-aea4-82a27844b28f)

On the left side navigation menu, the Power Platform menu is displayed. Here you can switch to powerautomate, powerbi, powerpages, copilot studio and powerplatform admin center.

![image](https://github.com/user-attachments/assets/129e52a7-4edc-4e39-806c-debe9a4e23a9)

The docs describe to go to [Power Apps Developer Plan](https://powerapps.microsoft.com/developerplan/) and to select Existing user? Add a dev environment. Now this does not work if you already configured an environment in the past, meanwhile the environment has been archived and you want to reactivate the environment.

Go to https://admin.powerplatform.microsoft.com/.

![image](https://github.com/user-attachments/assets/9b32ec43-5a75-4bd8-acc1-11534a869184)

Select your environment, add a dataverse.

![image](https://github.com/user-attachments/assets/816453e7-0629-4537-a854-444a37740f3c)

It takes maybe a few minutes, until the environment shows up as ready.


Inside the virtual machine, goto https://powerautomate.microsoft.com/ and proceed with a login.

Select my flows > Desktop flows. Click on start a free trial.

![image](https://github.com/user-attachments/assets/459ca526-4aed-46b9-934d-366d55a74dbb)

After that, click on the Install 'Power Automate for Desktop' button.

![image](https://github.com/user-attachments/assets/5c345db7-1551-4c3f-b8f0-bb00c35359b9)

Click through the installer, including the extension installation.

Login.

Next you see the welcome screen, and also - for a short time - the invitation for the free Automation in a day course.

![image](https://github.com/user-attachments/assets/53d64771-10bb-4dbf-98d7-cd6dccbe17db)

Click on 'Go Premium'.

![image](https://github.com/user-attachments/assets/a43dd28c-f7f7-45ea-80cc-0849b7aa9d8e)

Select 'start trial'. If you already had once a trial, you have the possibility to purchase licenses or to submit a request.

![image](https://github.com/user-attachments/assets/8f0ac323-fb6e-41dd-a1e6-1deca3c3927a)


Next, start 'Power Automate machine runtime'.

![image](https://github.com/user-attachments/assets/91268abb-b751-4f0e-be67-1bc0593d79e2)


In the machine settings, select the environment configured before to register.

![image](https://github.com/user-attachments/assets/2735dfe5-955a-4aaa-82fb-fe18ff039e21)

The successful registration is displayed.

![image](https://github.com/user-attachments/assets/4bbe5f13-07a4-4316-a845-f8e244401c5b)

Close the Power Automate machine runtime application.

Be aware. The logged-in user must have the appropriate Environment Maker or desktop Flow Machine Owner role permission to register machines.

Meanwhile in my homelab, I've started the Microsoft Windows Server 2025 Datacenter (Desktop Experience) insider upgrade from OSbuild 26040 to 26280.

From the lab data packages, browse to 'Prerequisite Lab #1 Install Contoso Coffee Shop Invoicing management app'.

![image](https://github.com/user-attachments/assets/0e0b306f-bbb4-4775-ac06-5b1eeb1d9969)

Accordingly to the docs, there should be a .exe and an .msi. In my case, only the .msi has been inside the directory.

I started the .msi setup and clicked through the installer.

![image](https://github.com/user-attachments/assets/ee8cd508-2bec-4de3-89ae-5ff37fb7fca2)

I launched the Contoso Invoicing app from the desktop icon, and pinned it to the taskbar as suggested from the docs.

Next, create a new record in invoicing.

![image](https://github.com/user-attachments/assets/c809c1fe-8816-449a-9188-2d823fd71ab3)

Enter the data. Click on save.

![image](https://github.com/user-attachments/assets/e65fd257-c434-439e-b267-0b16677b3751)

Meanwhile, have alook to your email. If you submitted a request for trial licenses, you might be surprised to get an approval email with your  text in it.

![image](https://github.com/user-attachments/assets/b8f40f0a-8d3d-405c-a8b5-6f99afc8c584)

Approve it. The weblink opens the admin.microsoft.com webportal.

![image](https://github.com/user-attachments/assets/f4265edc-98ec-4859-ba68-ecd227889a58)

This sort of license isn't available in the actual homelab.

![image](https://github.com/user-attachments/assets/21cc01ba-c1fd-4ad1-8e90-1c097e495d78)


'Power Automate Per User with Attended RPA Plan' - I haven't found this license type as a trial on the marketplace.

![image](https://github.com/user-attachments/assets/15b99a4b-1701-424c-86f2-888f678f17bc)


The Microsoft doc on https://www.microsoft.com/en-us/power-platform/blog/power-automate/use-power-automate-self-assisted-premium-trials-to-run-both-attended-and-unattended-rpa/ is outdated. The trial needed does not exist.

![image](https://github.com/user-attachments/assets/aa10ac00-9105-4d71-b2cf-0ca3eb7cbf8e)

Instead of it, the pricing page shows the following options.

![image](https://github.com/user-attachments/assets/0064fa17-eb2f-4067-bb3b-1b19f8896f67)

After some research, I've found out that there is a Power Apps Developer plan.

On the following docs you'll find an overview what's included in the Power Apps Developer plan: https://github.com/MicrosoftDocs/power-platform/blob/main/power-platform/admin/power-automate-licensing/deep-dive-on-specific-license.md

![image](https://github.com/user-attachments/assets/3f27d011-fac8-482b-ac3f-4b44a23174e9)

After the registration using the Power Apps Developer registration on https://www.microsoft.com/en-us/power-platform/products/power-apps/?market=ch,
the admin webportal shows up the 3 trial licenses.

![image](https://github.com/user-attachments/assets/39233eee-3fe7-4b82-bb39-2c0c3863f572)

Good to know, on this page all Power-related trials are listed: https://www.microsoft.com/en-us/power-platform/try-free

And the admin powerplatform webportal shows up with additional two developer environments.

![image](https://github.com/user-attachments/assets/ecdf59f1-d7f8-4a99-8b0e-8990a7c1cfad)


## Hosted machine environment

The hosted machine setup accordingly to https://learn.microsoft.com/en-us/training/modules/install-required-software-online-workshop/hosted-machine-optional is for unattended desktop flows.

![image](https://github.com/user-attachments/assets/5d6be39e-6422-4435-9c58-d90b01134fb8)

![image](https://github.com/user-attachments/assets/9d49cc20-2fb5-40ea-8a02-614494f98720)

![image](https://github.com/user-attachments/assets/3670f053-8d8e-4827-a184-1bf803693009)

![image](https://github.com/user-attachments/assets/758e29f4-b751-4e42-adc1-34e8f135d0a2)

![image](https://github.com/user-attachments/assets/e01b487c-780a-4b7c-ad4b-25a13b31964c)

Please note that the Intune license is necessary as well.  

Accordingly to https://learn.microsoft.com/en-us/mem/intune/fundamentals/free-trial-sign-up navigate to the [Intune set up account page](https://go.microsoft.com/fwlink/?linkid=2019088) and setup your account. For the trial specify the billing account details and payment method.

![image](https://github.com/user-attachments/assets/fb429089-4faf-413f-8fcd-fa168725eab8)

Without the Intune license, you will get an error.

![image](https://github.com/user-attachments/assets/24dc6306-1f50-4316-9bb0-44a2f8c733f7)

Note: The time needed to provision a hosted machine varies depending on the configuration of the hosted machine. It can take over 30 minutes for the machine to be ready for access.

After the virtual machine has been provisioned, you see the following readiness information.

![image](https://github.com/user-attachments/assets/ce7a1d2d-eec1-4fca-8a5c-db4211bda5f5)

To access the hosted machine, select open in browser from the menu.

![image](https://github.com/user-attachments/assets/c213998a-e77e-4757-8024-a2990eaf407d)

When connecting, the first time you see the In-Session settings information screen.

![image](https://github.com/user-attachments/assets/9e0bed46-8bfb-483e-bfd3-5d60c20e1040)

Login.

The desktop gets prepared.

![image](https://github.com/user-attachments/assets/661151c2-7853-4371-9a21-1cda0da409da)

As we can see, Power Automate already is installed.

![image](https://github.com/user-attachments/assets/d7c16033-1a81-4a0d-a818-99337aae69da)

That's it. The staging of all components has been finished.

