# Manual

## Table of Contents
1. [Introduction](#introduction)
2. [System Features](#system features)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [API Reference](#api-reference)
6. [Troubleshooting](#troubleshooting)
7. [Contributing](#contributing)
8. [License](#license)

---

## Introduction
Welcome to the technical documentation for BIKE (Biomedical Knowledge Explorer), a visual analytics tool leveraging a large language model approach to explore the semantic embedding space of massive publications. This document provides comprehensive information about the installation, configuration, usage, and maintenance of the application.

---

## System Features

The system aims to provide the following three types of features to support the exploration of publication dataset. 

1. Data-related features 

This category includes features related to data handling, such as data ingestion, data processing, data storage, and data security. It also encompasses features for data normalization, integration, to ensure data quality. In addition to the metadata from publication data sources, more information (e.g., citation, semantic embedding, summarized topic) is added to provide more insights and help users to better understand and explore the data. 

 

2. Functional features 

To facilitate the usage of our BIKE system in addressing real-world use cases, a variety of functionalities are needed. These features are the core functionalities of the system that directly interact with the user. This includes search and retrieval functions, data visualization, user interaction interfaces, analytics and reporting tools, collaboration tools, and any other features that enable the user to perform tasks. BIKE system should provide intuitive and interactive ways to help users "dive in" the visualization and gain insights from examining the data interactively. 

 

3. Non-functional features 

Non-functional requirements refer to the aspects of the BIKE system that define its quality and user experience such as performance, scalability, reliability, usability, and maintainability. It also covers security, compliance, and accessibility considerations. 

 

4. Support features. 

In addition to the system features, support features that aid the user in navigating and utilizing the system efficiently are also needed. It can include tutorials, help sections, customer support, feedback mechanisms, and documentation. 

 

More details will be listed in the following sections. 
**Key Features:**
- Feature 1
- Feature 2
- Feature 3

---

## Installation
Follow the steps below to install the application.

### Prerequisites
- Node.js (version X.X.X or higher)
- npm (version X.X.X or higher)
- Python (version X.X.X or higher)

### Steps
1. Clone the repository:
    ```bash
    git clone https://github.com/your-username/your-repo.git
    ```
2. Navigate to the project directory:
    ```bash
    cd your-repo
    ```
3. Install dependencies:
    ```bash
    npm install
    ```
4. Set up the backend:
    ```bash
    cd backend
    pip install -r requirements.txt
    ```

---

## Configuration
Configure the application by following these steps.

### Environment Variables
Create a `.env` file in the root directory and add the following variables:
```plaintext
DATABASE_URL=your-database-url
SECRET_KEY=your-secret-key
