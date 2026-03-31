# 🚀 AI Lead Generation Automation using n8n

An **AI-powered lead generation automation workflow** built with **n8n** that identifies marketing decision-makers from company domains and enriches their contact information using the **Apollo API**.

This workflow automates the process of discovering **qualified B2B leads**, extracting professional data, and structuring it for outreach or CRM systems.

---

## 📌 Project Overview

Manual lead generation is time-consuming. This project automates the process by:

1. Taking **company domains** as input  
2. Using **Apollo API** to find relevant professionals  
3. Extracting **marketing decision-makers**  
4. Enriching their **contact details**  
5. Structuring the data for **sales outreach or CRM systems**

The workflow runs automatically and processes responses using **JavaScript scripts inside n8n**.

---

## ⚡ Features

- ✅ Automated **B2B lead discovery**
- ✅ **Apollo API integration** for contact enrichment
- ✅ Identification of **marketing decision-makers**
- ✅ Extracts **email, phone, job title, and LinkedIn profiles**
- ✅ **JavaScript automation** for response parsing
- ✅ Structured output for **CRM / outreach tools**
- ✅ Fully automated **n8n workflow**

---

## 🛠 Tech Stack

- **n8n** – Workflow automation platform  
- **Apollo API** – Lead enrichment and prospect data  
- **JavaScript** – Data processing inside workflow  
- **REST APIs** – Data retrieval  
- **JSON** – Data structure and processing  

---

## 🏗 Architecture Diagram

```mermaid
flowchart LR

A[Company Domain Input] --> B[n8n Workflow Trigger]

B --> C[Apollo API Request]

C --> D[Retrieve Prospect Data]

D --> E[JavaScript Processing Node]

E --> F[Filter Marketing Decision Makers]

F --> G[Extract Contact Information]

G --> H[Structured Lead Data]

H --> I[CRM / Sales Outreach / Database]
```

---

## 🔄 Workflow Process

1️⃣ Input **company domains**

2️⃣ n8n sends a **request to Apollo API**

3️⃣ Apollo returns **organization and employee data**

4️⃣ JavaScript node processes the API response

5️⃣ Filters **marketing decision-makers**

6️⃣ Extracts **contact details**
- Email  
- Phone  
- Job Title  
- LinkedIn Profile  

7️⃣ Outputs structured **lead dataset**

---

## 📊 Example Output

```json
{
  "name": "John Doe",
  "job_title": "Marketing Manager",
  "company": "example.com",
  "email": "john@example.com",
  "phone": "+1-234-567-890",
  "linkedin": "https://linkedin.com/in/johndoe"
}
```

---

## 🎯 Use Cases

- B2B **Lead Generation**
- **Sales Prospecting Automation**
- **Marketing Outreach**
- **CRM Data Enrichment**
- **Growth Hacking Workflows**

---

## 🚀 Future Improvements

- Integrate **AI lead scoring**
- Add **email outreach automation**
- Export leads to **Google Sheets / CRM**
- Add **LinkedIn automation**
- Implement **deduplication and validation**

---
