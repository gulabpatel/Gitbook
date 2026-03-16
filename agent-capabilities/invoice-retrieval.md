# Invoice Retrieval

### Category

**Post-Sale Information**

### Summary

This flow enables customers to request order-related documents such as invoices, order confirmations, and shipping documentation. The chatbot verifies customer identity, retrieves eligible documents from the ERP system, and facilitates automated emailing of the selected PDF. The design supports single or multiple order scenarios, guiding customers through a simple, structured process.

***

## Flow Overview

The chatbot identifies the type of document requested, verifies the customer’s identity, locates recent documents, and arranges for the chosen PDF to be emailed directly.

***

## 1. Identifying the Customer’s Request

The flow begins by understanding what the customer needs. Typical requests include:

* Invoice
* Order confirmation
* Shipping documentation
* Sales order copies

If the customer is not logged in, the chatbot requests that they log in or verify their email before proceeding.

***

## 2. Email Verification

#### ✔ Logged-In Customers

The customer’s email is automatically available.

#### ✔ Not Logged In

The chatbot asks for the user’s email and validates it against the ERP records.

#### ❌ If the Email Is Not Found

* The customer is asked to try again
* After repeated failure, the chatbot directs the customer to support

This ensures documents are only shared with verified individuals.

***

## 3. Retrieving Order Documents

When a valid email is confirmed, the chatbot searches the ERP system for:

* Sales orders
* Corresponding invoices

The lookup typically covers the past 90 days, ensuring recent documents are prioritized.

#### ❌ If No Documents Are Found

The chatbot informs the customer and suggests alternatives, such as requesting a quote if they are looking for pricing-related documentation.

***

## 4. Document Selection

#### Single Match

If only one sales order or invoice is found, the chatbot presents a confirmation button to request the document.

#### Multiple Matches

If several orders or invoices are found within the date range, the chatbot displays a list and asks the customer to select the relevant one.

This ensures customers can easily locate the exact document they need.

***

## 5. Emailing the Document

Once a document is selected, the chatbot triggers a request to the ERP API to email the PDF.

The chatbot informs the user:

> “Your document will be emailed within 15 minutes.”

After sending the request, the chatbot presents the option to request additional documents.

***

## 6. Completion

#### If the Customer Wants Another Document

The process restarts, allowing retrieval of multiple files in a single session.

#### If Not

The flow ends with a confirmation message.

***

