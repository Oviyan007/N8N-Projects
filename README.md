N8N Projects
============

A collection of **automation workflows built using n8n** that streamline everyday business tasks --- from handling emails and generating invoices to automating job applications, marketing content, and deal tracking.

* * * * *

Workflows
------------

### 1\. Email Classification

**Description:**\
Automatically classifies incoming emails into predefined categories (e.g., Sales, Support, Promotions) using AI or keyword logic, and routes them for quick handling.

**Features:**

-   Monitors incoming emails (IMAP/Gmail trigger)

-   Uses AI or rule-based logic to categorize messages

-   Automatically sorts or forwards emails based on classification

**Screenshot:**\
<img width="2922" height="1713" alt="Screenshot 2025-08-01 212124" src="https://github.com/user-attachments/assets/d69e5c6d-5b90-41a4-86fa-fcf3a1519941" />


* * * * *

### 2\.Invoice Generation

**Description:**\
Fetches order or billing data from Google Sheets, generates professional HTML invoices, and emails them directly to customers.

**Features:**

-   Retrieves client and billing data from Sheets

-   Generates invoices dynamically in HTML format

-   Sends invoice to the customer via email

**Screenshot:**\
<img width="3825" height="1365" alt="Screenshot 2025-06-25 204319" src="https://github.com/user-attachments/assets/deb226cd-2924-4a12-abe3-6ad74c0f561a" />
--

**Output:**
--
<img width="2960" height="1739" alt="Screenshot 2025-06-25 204622" src="https://github.com/user-attachments/assets/1faa28b9-52cd-4b4e-9b4d-8e3f349048f6" />



* * * * *

### 3\. Job Listing & CV Generator

**Description:**\
Filters relevant job listings, automatically generates a CV for each selected role, and stores all information in Google Sheets for easy access.

**Features:**

-   Fetches and filters jobs based on predefined keywords or conditions

-   Uses AI to auto-generate a CV tailored to each job

-   Stores job details and CV links in Sheets

**Screenshot:**\
<img width="1647" height="436" alt="image" src="https://github.com/user-attachments/assets/c498913d-71f3-4d63-89e7-8e35437d9b40" />


* * * * *

### 4\. Marketing Poster Generation (Banana API)

**Description:**\
Takes a product image and description from a form, converts them into a Base64 string, and generates a detailed AI prompt. The workflow then calls the **Banana Model API** to create a high-quality marketing poster image.

**Features:**

-   Accepts product image and description via form input

-   Converts image to Base64 format

-   Uses AI to craft a detailed image-generation prompt

-   Calls Banana API to create the poster

-   Converts output Base64 image back for display

**Screenshot:**\
<img width="3313" height="850" alt="Screenshot 2025-09-28 091907" src="https://github.com/user-attachments/assets/585b5960-55a9-4888-ba17-bee8ee52e0b8" />

**Output**
<img width="3313" height="850" alt="Screenshot 2025-09-28 091907" src="https://github.com/user-attachments/assets/7f6c3e10-074f-46e3-bbf6-23ffeba1adfb" />
<img width="3313" height="850" alt="Screenshot 2025-09-28 091907" src="https://github.com/user-attachments/assets/3e9d4f7e-7749-42be-a819-15d99fedb393" />



* * * * *

### 5\. Smart Deal Watcher (Flipkart + Telegram Integration)

**Description:**\
Tracks product prices on Flipkart and sends alerts via Telegram when deals drop below a desired price.

**Features:**

-   Integrated with Telegram for input and alerts

-   Users send product URL and target price through Telegram

-   Stores data in Google Sheets

-   Runs every 3 hours to monitor product prices

-   Sends Telegram notification with current price and product link when deal is found

**Screenshot:**\
<img width="3030" height="1550" alt="Screenshot 2025-08-01 224804" src="https://github.com/user-attachments/assets/7156155b-d943-4ed8-9acd-44d897cdfa5d" />



* * * * *

How to Use
-------------

1.  Clone or download this repository.

2.  Open your **n8n dashboard**.

3.  Import the desired `.json` workflow file.

4.  Configure necessary credentials (API keys, Gmail, Telegram, Google Sheets, etc.).

5.  Activate the workflow to start automation.

* * * * *

Requirements
---

-   n8n (self-hosted or cloud version)

-   API credentials for connected services (Gmail, Google Sheets, Telegram, Banana API, etc.)

* * * * *

Author
------------

**Oviyan007**\
Automation Developer | n8n Enthusiast
