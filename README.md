# Automated Form-to-Email System

## Project Overview

This project automates customer enquiry handling using **n8n**, Google Sheets and Gmail.

When a customer submits an enquiry form, the workflow automatically:

1. Collects the customer's details.
2. Stores the enquiry in Google Sheets.
3. Sends an acknowledgement email to the customer.
4. Sends a notification email to the business owner.

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer submits enquiry form] --> B[n8n Form Trigger]
    B --> C[Google Sheets - Append Row]
    C --> D[Gmail - Customer Confirmation]
    D --> E[Gmail - Business Notification]
```

## Technologies Used

- n8n – Workflow automation
- Google Sheets – Enquiry database
- Gmail – Automated email notifications
- Docker – Local n8n deployment

## Workflow Features

- Automated enquiry collection
- Google Sheets data storage
- Customer confirmation emails
- Business owner notifications
- Automated workflow execution

## Workflow Screenshots

### Complete n8n Workflow
![Complete n8n Workflow](<img width="1722" height="963" alt="image" src="https://github.com/user-attachments/assets/da3fac85-4b8c-491e-b6d3-f352f044fa21" />)

### Successful Email Notifications
![Email Notification](<img width="902" height="800" alt="image" src="https://github.com/user-attachments/assets/67909def-f09a-4dcb-bb51-19491939d031" />
)

## Project Status

Completed and tested successfully using a locally hosted n8n instance.

## Future Improvements

- Add error handling and retry mechanisms.
- Add duplicate enquiry detection.
- Improve email templates.
- Add customer enquiry status tracking.

## Disclaimer

This repository contains a sanitized workflow export. No API keys, OAuth credentials or private customer information should be included.




