# Azure-Timer-Function

Azure Timer Function – Automated Order Cleanup & Archival

This project implements an automated data cleanup and archival system using Azure Functions (Timer Trigger), Azure SQL Database, and Azure Blob Storage.
It runs on a schedule and performs:

- Archival of old SQL rows into NDJSON format
- Uploading archive files to Blob Storage
- Deleting the archived records from SQL
- Fully automated nightly cleanup

Architecture Overview

1️⃣ Azure Function – Timer Trigger

- Runs automatically every day at 2:00 AM UTC (configurable).
- Function responsibilities:
- Connect to Azure SQL
- Fetch orders older than 30 days
- Convert them into NDJSON lines
- Upload archive file to a Blob container
- Delete the archived rows from SQL

2️⃣ Azure SQL Database

3️⃣ Azure Blob Storage

Function Flow :
- Timer trigger fires
- Connect to Azure SQL using ODBC
- Query orders older than 30 days
- Convert rows → NDJSON string
- Upload file → Blob Storage
- Delete the same rows from SQL
- Log success (or errors)

Timer Schedule (function.json) :

Scheduled to run daily at 2:00 AM UTC:
- "schedule": "0 0 2 * * *"

For local testing :
- "schedule": "0 */1 * * * *"

Technologies Used :

- Azure Functions (Python)
- Timer Trigger Bindings
- Azure SQL (ODBC + pyodbc)
- Azure Blob Storage
- Python 3.10

Status

- Timer Trigger working
- SQL connection tested
- Archival folder structure created
- Cleanup logic verified
- Fully ready for deployment






