# ClinicalNLP Bike User Manual

## Table of Contents
1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Features](#features)
4. [Welcome Panel](#welcome-panel)
4. [Dropdowns](#dropdowns)
    - [Dataset Dropdown](#dataset-dropdown)
    - [View Dropdown](#view-dropdown)
    - [Help Dropdown](#help-dropdown)
10. [FAQ](#faq)
10. [Support](#support)
10. [License](#license)

---

## Introduction
Welcome to the **ClinicalNLP Bike** user manual. This guide will help you understand how to use our website, access its features, and get the most out of your experience.

### What is ClinicalNLP Bike?
ClinicalNLP Bike is a powerful tool designed to support the exploration of publication datasets using advanced natural language processing (NLP) techniques. It provides a comprehensive platform for researchers, data scientists, and healthcare professionals to gain insights from publication data.

### Target Audience
This manual is intended for all users of the ClinicalNLP Bike website, including researchers, data analysts, and healthcare professionals who want to leverage NLP for their data exploration needs.

---

## Getting Started
To begin using the ClinicalNLP Bike website, follow these steps:

### Registration
1. Visit the [ClinicalNLP Bike website](https://clinicalnlp.org/bike/).
2. Click on the **Sign Up** button at the top right corner.
3. Fill in the registration form with your details and submit.
4. Check your email for a confirmation link and click on it to verify your account.

### Logging In
1. Visit the [ClinicalNLP Bike website](https://clinicalnlp.org/bike/).
2. Click on the **Log In** button at the top right corner.
3. Enter your credentials and click **Log In**.

### Navigation
- After logging in, you will be directed to the dashboard where you can access all features of the website.
- Use the main menu to navigate through different sections such as data exploration, visualization tools, and support.

---

## Features
The ClinicalNLP Bike website offers several features to enhance your experience:

### BIKE - System Features
The system aims to provide the following three types of features to support the exploration of the publication dataset.

#### 1. Data-related features
This category includes features related to data handling, such as data ingestion, data processing, data storage, and data security. It also encompasses features for data normalization and integration to ensure data quality. In addition to the metadata from publication data sources, more information (e.g., citation, semantic embedding, summarized topic) is added to provide more insights and help users to better understand and explore the data.

#### 2. Functional features
To facilitate the usage of our BIKE system in addressing real-world use cases, a variety of functionalities are needed. These features are the core functionalities of the system that directly interact with the user. This includes search and retrieval functions, data visualization, user interaction interfaces, analytics and reporting tools, collaboration tools, and any other features that enable the user to perform tasks. The BIKE system should provide intuitive and interactive ways to help users "dive in" the visualization and gain insights from examining the data interactively.

#### 3. Non-functional features
Non-functional requirements refer to the aspects of the BIKE system that define its quality and user experience such as performance, scalability, reliability, usability, and maintainability. It also covers security, compliance, and accessibility considerations.

#### 4. Support features
In addition to the system features, support features that aid the user in navigating and utilizing the system efficiently are also needed. This can include tutorials, help sections, customer support, feedback mechanisms, and documentation.

---

## Welcome Panel
The Welcome Panel is initially loaded when the user accesses the website. 
<br>
![Website Panel](img source)

In the first column there is a list of publicly available datasets such as COVID-19, informatics, and more. These datasets are preloaded and allow the user to immediately begin exploring the data. 

In the second column there is a button to **Log in/Sign up** that allows users to access and experience the full features of the application. These include uploading custom datasets and saving PINEAPPLE marked up/annotated point cloud views. Beneath this is a **Help** section that provides the user with a list of resources. These include Get Started with Biomedical Knowledge Explorer, System Features and Documentation, and How it works?. 

---

## Dropdowns
The dropdown menu is located in the top right corner of the screen. 
<br>
![dropdown menu](new image)

---

## User Dropdown
Before users have access to the User dropdown, they must first sign in through the **Sign in** button. This prompts a pop-up window that enables the user to sign in through the google authentication service. Once the user is signed in, the button is replaced by a Profile dropdown menu. 
<br>
![dropdown menu after signed in](image)

When clicking the dropdown, users are presented with three options: <br>

### 1. My Profile
Selecting **My Profile** opens a pop-up window that allows the user to see their personal information. 
<br>
![My Profile pop-up](image)

In the pop-up there are three tabs. The first tab *My Account**, displays basic information including the name and email of the user. The second tab **Quota and Usage** displays how many datasets the user has uploaded and how many messages the user has sent with respect to quota or maximum allowance. The final tab **Logs** displays recent log statements pertaining to the user's dataset pipeline progress PINEAPPLE. The user can click the **Refresh** button to retrieve any new logs from the backend.  

### 2. My Datasets
Selecting **My Datasets** opens a pop-up window that allows the user to see information about their uploaded datasets. 
<br>
![My Datasets pop-up](image)

In the top left, users can select **Refresh List** to refresh the status updates of their datasets. Next to this, users can upload their own personal dataset by selecting **+New Dataset**. This opens another pop-up window. 
<br>
> ![Upload Dataset pop-up](image)

> In the first section of this window, the user is able to upload a dataset in two different formats. Datasets can be created from a PubMed query such as "COVID-19"[MeSH Terms] or "type 2 diabetes mellitus"[All Fields] or using a list of PMIDs. Users can select the radio buttons to specify which format they would like to use, and they can also consult the [PubMed User Guide](https://pubmed.ncbi.nlm.nih.gov/help/) which is linked underneath the format options. 

> Below the format options, there is a text box for the user to type in/paste their PubMed query or PMID list. Beneath the text box, there is a button **Estimate Size** that PINEAPPLE. Finally, users can select **Upload dataset of the above query** to begin uploading the dataset into the backend pipeline PINEAPPLE. 

> At the bottom of the pop-up users can select **Back to My Datasets** to go back to the My Datasets pop-up or **Close** to exit the pop-up window fully. 

In the top right, there is a text-box that allows users to filter their datasets using keywords. Next to this is a corresponding clear button to clear the input.  

In the main body of the pop-up, a list of the user's uploaded datasets is displayed with information on the 
Dataset, Type, Status, Last Updated, and Actions (actions PINEAPPLE?). Note: a user is only allowed a maximum of 10 personal datasets. 

### 3. Sign out.
**Sign out** allows the user to sign out of their profile. 

---

## Dataset Dropdown
The Dataset dropdown allows users to select different datasets available in the ClinicalNLP Bike system. Users can switch between datasets to explore various data points and gain insights from different sources.

When clicking the dropdown, users are presented with two options: <br>

### 1. Load from Local File
**Load from Local File** allows the user to select a TSV file from their local storage and upload the data points to the ClinicalNLP Bike website. Note that this file must be in .TSV format. After a file is selected, the user can **Load the Selected File**. Depending on the size of the file, this can take as long as PINEAPPLE hours. When the file is uploaded, it is run through the BIKE internal pipeline to allow the user to properly view and interact with the data. 

### 2. Load from Sample
**Load from Sample** allows the user to select one of the pre-uploaded datasets available for user interaction and investigation. 

---

## View Dropdown
The View dropdown provides options for users to change what is displayed. 

When clicking the dropdown, users are presented with four options: <br>

### 1. Year Bar Chart
**Year Bar Chart** allows the user to add or remove the component from the bottom of the screen. This component displays a bar chart of the number of points in the graph by year.
<br>
![Year Bar Chart](https://github.com/user-attachments/assets/440df550-611b-4fff-8e68-4917a6175031)

Clicking and dragging on either of the bars within the red circles in the image above adjusts the timeframe window for the dataset. Therefore, dragging the left bar to the center of the rectangle limits the data to the years 2018 to 2023. Additionally, users can drag the window after shortening the endpoints by clicking on the top of the window in the blue circle and sliding in either direction to adjust the timeframe. In this case, the window can be slid to the left to include the years 2015 to 2020. Users can also click on the bar graph itself and drag in either direction to move the window. Finally, users can create their own window by clicking anywhere in the rectangle (for example, the green dot) and dragging out to their desired window length. 

As the window timeframe is adjusted, the points in the graph reflect the changes. Thus, by shortening the window to 2018 to 2023, only points within this timeframe will appear while the other points will become dormant. 

### 2. Copilot
**Copilot** allows the user to communicate with a chatbot. After clicking the button, the Copilot window pops up and displays the following: <br>
![Copilot pop-up](https://github.com/user-attachments/assets/982794a3-eea1-452d-a62d-e57b3481c046)

<!-- Please navigate to [chatbot](#chatbot) for a more detailed overview. -->
#### A. Clear Conversation
**Clear Conversation** allows the user to clear the current chat history.

#### B. Menu
**Menu** brings up options to allow the user to export chat history and change the AI chatbot model. Users can export the current chat history or all chat histories as a JSON file. Furthermore, users can change the chatbot model to numerous options: OpenAI GPT-4.0, OpenAI GPT-3.5-Turbo, Google AI Gemini 1.0 Pro, Anthropic Claude 3 Sonnet, Me-LLaMA 70B. 
<br>
![Copilot Menu](https://github.com/user-attachments/assets/fed45468-fd88-46de-92cd-2806499264be)

Note: PINEAPPLE about API access tokens in application settings.

#### C. Input Bar
In the **Input Bar** users can type out their question and press `return` to submit. The **x** button on the right clears the current input. 

#### D. Voice Transcription
The **Voice Transcription** button allows users to speak-to-text utilizing their local system's microphone. After pressing the button, users can ask their questions out loud and press the button again to stop the transcription. The default voice transcription model is built into the Web Audio API. Users can change the model to OpenAI's Whisper Transcription Service in the application [Settings](#settings). 

#### E. Send
The **Send** button submits the user input text to the backend model. 

### 3. Full Screen
**Full Screen** allows the user to enter full screen mode. To exit full screen, press `esc`.

### 4. Preferences
**Preferences** allows the user to edit the color theme. After clicking **Preferences**, click **Color Theme**. This brings up options for **Dark** and **Light** mode. The default color theme for the ClinicalNLP Bike application is dark mode. 

---

## Help Dropdown
The Help dropdown contains resources to assist users in navigating and utilizing the ClinicalNLP Bike system. This includes links to tutorials, documentation, and contact information for support. It ensures users have access to the necessary tools to effectively use the system.

When clicking the dropdown, users are presented with three options: <br>

### 1. About
**About** allows the user to PINEAPPLE.

### 2. Report Issue
**Report Issue** allows the user to PINEAPPLE.

### 3. Developer Tools
**Developer Tools** allows the user to gain more access to the website functions. The user is presented with three options: **Axes Helper**, **FPS Monitor**, **DatGUI Console**.

**Axes Helper** turns on the axes lines for the 3JS plot of points. <br>
**FPS Monitor** turns on the FPS Monitor PINEAPPLE. <br>
**DatGUI Console** turns on the open control DatGUI Console PINEAPPLE. <br>

---

## FAQ

### How do I reset my password?
- Go to the **Log In** page and click on the **Forgot Password?** link. Follow the instructions to reset your password.

### How can I contact support?
- Visit the **Support** section from the main menu and click on **Contact Support**. Fill out the form to submit your query.

### What should I do if I encounter a bug?
- If you encounter a bug, please report it through the **Contact Support** page. Provide as much detail as possible to help us resolve the issue quickly.

### Can I collaborate with other users on the platform?
- Yes, the BIKE system offers collaboration tools that allow you to work with other users. Visit the **Collaboration** section for more details.

---

## Support
If you need further assistance, please reach out to our support team through the **Contact Support** page. We are here to help you with any issues or questions you may have. Our typical response time is 24-48 hours.

---

## License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/clinicalnlp/bike/blob/main/LICENSE) file for more details.

---

Thank you for using ClinicalNLP Bike. We hope you have a great experience!
