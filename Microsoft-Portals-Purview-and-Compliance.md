Lately, having activated the Microsoft Developer Program, and created a new tenant, the amount of management portals increased, so for Purview and Compliance.

The Compliance Portal still is labeled as Microsoft Purview, because earlier it was one portal only, but the content between purview.microsoft.com and compliance.microsoft.com is different.
In Compliance Portal you can do assessments, improvement actions, etc. and Compliance Manager measures the progress in completing actions that help reduce risks around data protection and regulatory standards. 
The Purview Portal spans data security, governance and compliance across Microsoft365, Microsoft Azure, Microsoft Fabric and other cloud platform as well.

Useful weblinks
-

Microsoft Purview: https://purview.microsoft.com/

Microsoft Compliance: https://compliance.microsoft.com/

Roadmap: https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=Microsoft%20Syntex%2CMicrosoft%20Purview%20compliance%20portal%2CPreview%2CGeneral%20Availability#owRoadmapMainContent

Microsoft Purview Customer Experience engineering (CxE): https://microsoft.github.io/ComplianceCxE/playbooks/AIP2MIP/CompareAIP2MIP/


Roadmap
-
Microsoft is quite active to make new functions available for preview. here a roadmap extract to get an idea of projects in 2024.
![image](https://github.com/dcasota/m365-scripts/assets/14890243/918c52d8-af91-4f87-9bef-70260df3ccd6)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/aca7eb91-4db1-4256-8a4e-76cea6c18a0e)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/d53221c7-2988-48ef-9fe0-70541cedf11f)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/e82e6399-ad6e-4732-837f-542ef9042cbe)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/05f9354e-245e-4953-8ef0-89baebfc5f68)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/ea71517c-7133-47c7-af5e-8d8437246135)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/274209c0-c2d1-4251-a711-8b31be196af5)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/726d96bc-ca93-4e72-8b81-d95c25605483)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/ec02b060-9279-45ff-a834-1c16306dffc8)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/04d2dca2-8d93-4897-b225-7586593d0c20)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/00f8f634-cafe-4e36-9168-e88847ff3c1e)
![image](https://github.com/dcasota/m365-scripts/assets/14890243/81ad93d7-7984-4f19-8ca8-384c56f41900)


Impressions Purview Portal
-

<img src="https://github.com/dcasota/m365-scripts/assets/14890243/28c6f509-b06d-4874-8092-0116a3ffd84f" alt="image" width="1000">  
<br></br>
Information Protection, Insider Risk Management and Audit are redirected pages from compliance.microsoft.com.
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/72af6c03-81df-48b4-837d-43a594f19b12" alt="image" width="1000">  
<br></br>
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/055d9270-180f-4bd6-9d8b-288c2595f3d6" alt="image" width="1000">  
<br></br>
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/f3b87a6b-e2e7-4eb4-a000-f71a21e35342" alt="image" width="1000">  

Impressions Compliance Portal
-

<img src="https://github.com/dcasota/m365-scripts/assets/14890243/ab73b512-050e-4597-be30-37f5daaf72b4" alt="image" width="1000">  


There are quite a few management and privacy controls.
<br></br>
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/bd98cb79-7d3c-4034-9857-31f8c8aa4964" alt="image" width="200">  

<br></br>
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/b7892e0a-718e-412e-86b9-c2761bbed807" alt="image" width="200">  

<br></br>
<img src="https://github.com/dcasota/m365-scripts/assets/14890243/02f43cef-3781-4347-beaf-267d555e8bbf" alt="image" width="200">  


Configure Unified Labeling Scanner
- 

This is an attempt to make run unified labebling scanner, documented in
https://learn.microsoft.com/en-us/training/modules/apply-manage-sensitivity-labels/4-configure-on-premises-labeling-for-unified-labeling-scanner .


```
install-module -name AIPService
import-module -name AIPService
```

When you create an app registration, select App registrations.

![image](https://github.com/dcasota/m365-scripts/assets/14890243/01f6cc25-8611-4339-a54c-418c6df1b12d)

Select + New registration. Provide a meaningful name.

Select the Supported account type (or leave as default).
For the first time, I have spotted this possibility of choosing any Microsoft Entra ID tenant and personal Microsoft accounts.

![image](https://github.com/dcasota/m365-scripts/assets/14890243/f215d4aa-859d-4e68-a8bf-d5f7082847c9)

Set the Redirect url to: https://localhost. Select Register. Proceed with the step-by-step guide of https://learn.microsoft.com/en-us/training/modules/apply-manage-sensitivity-labels/4-configure-on-premises-labeling-for-unified-labeling-scanner.


