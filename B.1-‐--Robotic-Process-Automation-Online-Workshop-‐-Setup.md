In September 2024, Microsoft published a free 8 hour virtual workshop called Automation in a Day.   
It is also published as learning course https://learn.microsoft.com/en-us/training/paths/robotic-process-automation-online-workshop

I left the virtual workshop with more than 45 attendees after 1.5 hours because I wasn't prepared well for accomplishing the course target.

I decided to retry the course myself using the learning course material. This blog entry contains all my notes.

From a learning perspective, the course is part to prepare for the Microsoft Certified Power Automate RPA Developer Associate exam, see https://learn.microsoft.com/en-us/credentials/certifications/power-automate-rpa-developer-associate/?source=recommendations&practice-assessment-type=certification.

## Prerequisites

It is to be said that you need a fully functional Microsoft365 homelab. Unfortunately actually Microsoft does not offer a yearly subscription with an all-in-one sku for a full Microsoft365 homelab without the need to activate/cancel a bunch of trials.

Check the readiness of you homelab. Open the webportals which will be needed during the course.
- https://admin.microsoft.com/Adminportal
- https://admin.powerplatform.microsoft.com/environments
- https://make.powerautomate.com/environments
- https://app.powerbi.com/

The course outlines following prerequisites:
- Power Automate per user with attended RPA plan trial
- Power Apps trial
- Exchange mailbox
- [Files for completing exercises](https://aka.ms/AutomationIADStudent). This also includes optional labs in PDF format.

## Local Powerautomate environment
As a local Power Automate environment, I'm using VMware Workstation 17.5 and a Windows Server 2025 virtual machine.

VMware Workstation 17.x has had the issue, that it behaves slow on Windows 11.
Simply fix it, see https://community.broadcom.com/vmware-cloud-foundation/discussion/vmware-17-pro-very-slow-on-windows-11-22h2

Inside the virtual machine, download and extract https://aka.ms/AutomationIADStudent.

![image](https://github.com/user-attachments/assets/4e7512a9-dcaf-483b-a685-4d7d92cef9e2)

Have a look to the Instruction Deck pdf inside of the lab directory. It starts with all necessary information what's needed.

![image](https://github.com/user-attachments/assets/a4dd567c-cb31-4b72-b07f-668b51818596)


The goal of the lab is to stage an invoice processing for a virtual company, the Contoso Coffee shop.

![image](https://github.com/user-attachments/assets/eb6ffea4-1e16-466b-a6ac-dcd59f06b0a5)



