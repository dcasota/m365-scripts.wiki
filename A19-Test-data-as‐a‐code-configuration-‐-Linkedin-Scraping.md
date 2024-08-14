On the internet you will find a ton of tools to scrape data e.g. from Linkedin.

A easy-to-use tool is Axiom.ai.

## Prerequisites

Prerequisites are:
- Windows
- Google Chrome
- Axiom.ai login account (start with a free user account)
- Axiom.ai Google Chrome Extension
- Axiom.ai Desktop agent
- A Google Chrome Spreadsheet shared to contribute publicly.

Once all prerequisites are installed, in Chrome you find the extension window.

## Configuration of the project
Proceed with a login.

![image](https://github.com/user-attachments/assets/78bf2cf0-dbc7-409f-a811-bf130ad5d45b)

The sample project 'Scrape Page to Google Sheet' is a jumpstart project. This template easily scrapes the data from Linkedin and saves it to a Google spreadsheet.

The template consists of two steps.

![image](https://github.com/user-attachments/assets/57033ff0-132a-4096-a69b-388e85ddb0a1)

### Step1: get data from an URL

This steps consists of several input fields.

Specifiy the Linkedin url which is capable to list all employees as pageable list-

```
https://www.linkedin.com/search/results/people/?heroEntityKey=urn%3Ali%3Aorganization<identification>&keywords=<company>%20group&origin=CLUSTER_EXPANSION&sid=%3B8K
```

![image](https://github.com/user-attachments/assets/16ec2998-39eb-4c13-803c-1388820bf219)

![image](https://github.com/user-attachments/assets/ddc8e22b-b8f9-4098-921e-674afab208fc)

In 'Click 'Select' to choose the data you wish to scrape.', specify e.g. name, title, location and picture of Linkedin list objects. In the Axiom.ai extension you have to select click on two object so that the column is specified. In case of a different type of data e.g. image, it has to be specified on the data field.

![image](https://github.com/user-attachments/assets/ad704539-07cc-47bd-9e56-67abf630618d)

In 'Find pager (if any)', specify the pager button on the bottom of the Linkedin list.
![image](https://github.com/user-attachments/assets/0bb5f5c0-6beb-4346-a905-7520cbaf275c)

![image](https://github.com/user-attachments/assets/3ef071cc-acf5-4900-b264-6029d79dc6d5)

For max results, start with a small sample amount e.g. of 20 entries.

![image](https://github.com/user-attachments/assets/7d1a0710-de52-462d-ac4b-ca38d6a51d1f)

In the output preview, analyze if the data scraped matches with your needs.

![image](https://github.com/user-attachments/assets/96fe6a4e-f9de-4916-8953-6ed8a4e47ab0)

### Step2: Write data to a Google Sheet

In Step2, specify the shared Google spreadsheet, sheet name, DATA, write options and write method.

![image](https://github.com/user-attachments/assets/c896e637-8275-4b37-8254-0833ce4f9ed8)

## Project run
Save the project. Press 'run w/ desktop app'.

![image](https://github.com/user-attachments/assets/91ab9f71-54c1-48dc-8794-0d692a168432)

After the run, you should find the data in your Google spreadsheet.

![image](https://github.com/user-attachments/assets/b0cc665a-d7ed-41f4-9548-3212fd99c337)


## Run reports

In run reports, you can see the amount of time it took per project and the remaining time accordingly to your subscription.

In addition, you easily can modify an existing project. 

![image](https://github.com/user-attachments/assets/b1bb7948-3372-4e56-83a2-6be8042dcc61)

Be aware, do not delete projects in the free account subscription. It might delete a cascade of projects as well.
