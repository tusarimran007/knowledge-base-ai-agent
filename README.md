# Knowledge Base Training AI Agent 🤖

An automated AI Agent built with **Make.com** that monitors incoming queries from Google Sheets, retrieves relevant knowledge base context from Google Docs, generates intelligent responses using **Google Gemini AI**, and automatically delivers them via Gmail.



![Workflow Diagram](Knowledge%20base%20training%20workflow.png)

## ⚙️ How It Works (Workflow)

1. **Trigger (Google Sheets - Watch New Rows):** Monitors a connected Google Sheet for new rows/queries every 15 minutes.
2. **Knowledge Retrieval (Google Docs - Get Content of a Document):** Fetches the core training data and guidelines from a specified Google Doc.
3. **AI Processing (Google Gemini AI - Generate a Response):** Combines the incoming query with the retrieved knowledge base document to draft an accurate, context-aware response.
4. **Delivery (Gmail - Send an Email):** Automatically sends the AI-generated reply to the recipient's email address.

## 🛠️ Tech Stack & Modules

* **Automation Platform:** Make.com
* **Database / Trigger:** Google Sheets
* **Knowledge Base:** Google Docs
* **LLM / AI Engine:** Google Gemini AI
* **Email Delivery:** Gmail

## 🚀 How to Use This Blueprint

1. Download the `.json` blueprint file from this repository.
2. Log in to your **Make.com** account and create a new Scenario.
3. Click the **More (`...`)** menu at the bottom toolbar and select **Import Blueprint**.
4. Upload the downloaded `.json` file.
5. Connect your own **Google Sheets**, **Google Docs**, **Google Gemini AI**, and **Gmail** credentials to the respective modules.
6. Turn the scenario **ON**!
