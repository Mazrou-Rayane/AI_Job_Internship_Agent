# AI Job & Internship Agent

An AI-powered automation workflow built with **n8n** that collects job and internship opportunities, processes their descriptions using **Google Gemini**, and organizes the results in **Google Sheets**.

## Overview

Finding relevant job and internship opportunities can be time-consuming, especially when listings need to be reviewed and organized manually.

This project automates part of that process through an n8n workflow that retrieves job listings, processes their information using an LLM, and stores the results in a structured Google Sheets document.

## Workflow

The automation follows these main steps:

1. **Data Collection:** Retrieves job and internship listings through HTTP requests.
2. **Data Extraction:** Splits the retrieved results into individual listings.
3. **Data Cleaning:** Cleans and prepares job descriptions using JavaScript.
4. **AI Processing:** Uses Google Gemini to process and analyze each listing.
5. **Data Organization:** Processes the AI output and appends or updates the corresponding records in Google Sheets.
6. **Execution Management:** Uses looping and waiting mechanisms to manage workflow execution.

## Tech Stack

- **n8n** – Workflow automation and orchestration.
- **Google Gemini** – LLM-based job listing processing.
- **JavaScript** – Data cleaning and transformation.
- **HTTP/REST APIs** – Job listing retrieval.
- **Google Sheets** – Structured data storage and management.

## Workflow Architecture

```text
Manual Trigger
      |
HTTP Request
      |
   Split Out
      |
Clean Description
      |
Loop Over Items
      |
Google Gemini
      |
   ┌──┴─────────┐
   |            |
JavaScript    Wait
   |
Google Sheets
```

## Setup

1. Install and run n8n.
2. Import the `workflow.json` file into your n8n instance.
3. Configure the required Google Gemini credentials.
4. Configure Google Sheets credentials and select your destination spreadsheet.
5. Verify the HTTP request configuration.
6. Execute the workflow.

## Repository Structure

```text
AI-Job-Internship-Agent/
│
├── workflow.json
├── README.md
└── screenshots/
    └── workflow.png
```

## Notes

- Credentials and API keys are not included in this repository.
- You must configure your own credentials before running the workflow.
- The workflow may require adjustments depending on the source website and its API structure.

## Author

**Rayane Mazrou**

[GitHub](https://github.com/Mazrou-Rayane)
