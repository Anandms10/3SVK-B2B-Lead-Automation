# 3SVK B2B Lead Enrichment & Automated Verification Funnel

## Project Overview

This project is a Google Apps Script-based automation system developed as part of the 3SVK Ecosystem Platform internship.

The system processes B2B lead information using Google Sheets and Apps Script. It cleans incoming data, identifies duplicate records, validates email addresses, calculates lead scores, and routes records into appropriate categories.

## Technologies Used

- Google Sheets
- Google Apps Script
- JavaScript
- JSON
- Google Drive
- PropertiesService
- LockService

## Project Structure

The Google Spreadsheet contains the following sheets:

| Sheet | Purpose |
|---|---|
| Raw_Sample_Leads | Stores incoming sample leads |
| Leads_Master | Stores existing lead records |
| Clean_Leads | Stores validated leads |
| Review_Needed | Stores incomplete or conflicting leads |
| Run_Logs | Records pipeline execution results |
| Partner_Referral_Touchpoints | Tracks partner and referral activities |
| Public_Certificate_Records | Stores public certificate information |

A separate `certificates.json` file contains synthetic public certificate verification examples.

## Key Features

### 1. Data Cleaning
- Removes unnecessary spaces.
- Normalizes company names.
- Converts email addresses to lowercase.
- Validates email formats.
- Extracts and normalizes website hostnames.
- Identifies common free email providers.

### 2. Duplicate Detection and Routing
- Checks duplicate email addresses.
- Checks company and website-domain combinations.
- Identifies duplicate records within the current batch.
- Routes incomplete and conflicting records to manual review.

### 3. Lead Scoring

A deterministic scoring system assigns scores from 0 to 100 based on:

- Organization type.
- Team size.
- Automation readiness.

Lead categories:

- Workshop_Sponsor
- Workflow_Audit
- Partner_Referral

### 4. Execution Safety
- Uses LockService to prevent overlapping executions.
- Uses PropertiesService to store configuration.
- Implements a configurable daily execution limit.
- Uses try-catch-finally for error handling.
- Records successful and failed execution attempts.

### 5. Verification Data Separation
- Keeps partner/referral touchpoints separate from public certificate records.
- Uses a separate JSON file for public certificate examples.
- Avoids including personal information in public verification records.

## Testing Results

The pipeline was tested using 20 synthetic sample records.

| Test Result | Count |
|---|---:|
| Total records processed | 20 |
| Clean leads | 15 |
| Records requiring review | 5 |
| Successful pipeline execution | SUCCESS |

The sample data includes duplicate emails, company/domain conflicts, free email providers, and invalid email formats.

## How to Run

1. Open the Google Spreadsheet.
2. Navigate to Extensions → Apps Script.
3. Open `workflow.gs`.
4. Ensure the required sheets are available.
5. Run `setupProjectConfig()` once.
6. Select `runTestPipeline()` and click Run.
7. Check `Clean_Leads`, `Review_Needed`, and `Run_Logs`.

## Privacy and Data Handling

- Uses synthetic demonstration records.
- Does not require personal or sensitive customer information.
- Keeps public certificate examples separate from partner tracking.
- Does not expose personal information in public verification records.

## Current Limitations and Future Improvements

- Implement exponential backoff for transient external API or webhook failures.
- Improve registrable root-domain extraction using a public-suffix-aware method.
- Add stronger validation for missing or non-numeric company information.
- Connect external enrichment services through securely stored configuration.
- Integrate certificate records with an authorized verification data source.

## Conclusion

This project demonstrates the use of Google Apps Script and Google Sheets to automate B2B lead processing, data validation, duplicate detection, lead scoring, routing, and execution monitoring.

It provides a foundation for a more advanced lead enrichment and workflow automation system.

**Project:** 3SVK B2B Lead Enrichment & Automated Verification Funnel  
**Internship:** 3SVK Ecosystem Platform  
**Main File:** workflow.gs
