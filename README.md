README.md

# AI Customer Support Assistant

### Portfolio Project 01 — London Premium Coffee

An AI-powered customer support automation built using Make.com, Gmail, Google Sheets, and AI.

## 1. Project Overview

This project demonstrates how small businesses can use AI automation to manage customer enquiries more efficiently.

The system receives customer emails, analyses their questions, prepares suitable responses, and saves everything in a review queue for human approval.

## 2. The Business Problem

Small businesses often spend significant time responding to repetitive customer enquiries about:

- Product information
- Coffee prices
- Delivery availability
- Opening hours
- Customer complaints

Handling these enquiries manually can consume valuable time.

## 3. Proposed Solution

The automation uses AI to:

- Receive incoming customer emails.
- Retrieve approved business information.
- Classify customer enquiries.
- Generate professional response drafts.
- Save enquiries and responses in Google Sheets.
- Maintain human approval before sending replies.

## 4. Technology Stack

- Make.com — Workflow automation
- Gmail — Email integration
- Google Sheets — Business knowledge base and review queue
- Make AI Toolkit — AI-powered response generation
- Text Parser — Extracting structured response fields

## 5. Workflow

1. Gmail receives a customer enquiry.
2. Google Sheets retrieves business information.
3. Array Aggregator combines the information.
4. AI analyses the enquiry and prepares a response.
5. Text Parser separates the enquiry category and suggested response.
6. Google Sheets saves the results for human review.


### Workflow Overview

```text
Customer Email
      |
      v
Gmail – Watch Emails
      |
      v
Google Sheets – Get Business Information
      |
      v
Array Aggregator
      |
      v
Make AI Toolkit – Analyse and Draft Response
      |
      v
Text Parser – Extract Enquiry Type and Response
      |
      v
Google Sheets – Save for Human Review
```


## 6. Safety and Quality Controls

- No invented product prices.
- No unverified delivery promises.
- No invented opening hours.
- Missing information is referred for confirmation.
- Customer complaints receive polite responses.
- Human approval is required before sending responses.

## 7. Testing

Six sample customer scenarios were tested:

1. Opening-hours enquiry.
2. Delayed delivery complaint.
3. Product information enquiry.
4. Coffee pricing enquiry.
5. Business invitation.
6. Out-of-area delivery enquiry.

All six sample tests passed their expected checks.

## 8. Project Status

Working portfolio demonstration.

The project uses fictional business information for training purposes and has not yet been deployed for a real business.

## 9. Future Development Roadmap

- Improved error handling.
- More advanced enquiry classification.
- Additional business integrations.
- Automated reporting.
- Expanded testing with varied customer enquiries.

---

**Created as part of my AI Automation and Integration training.**



## 10. Project Screenshots

### Automation Workflow
![Make.com Workflow](screenshots/workflow-overview.png)

### Customer Review Queue
![Google Sheets Review Queue](screenshots/review-queue.png)

### Testing Evidence
![Testing Results](screenshots/testing-results.png)
