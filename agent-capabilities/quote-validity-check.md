# Quote Validity Check

### Category

**Pre-Sale Information**

### Summary

This flow allows customers to verify whether a quote they previously received is still valid. The chatbot checks for a quote reference, verifies the customer’s identity, retrieves the quote from the ERP system, and determines its current status. Depending on whether the quote is active, expired, or already converted into a sale, the chatbot offers appropriate next steps, such as forwarding the customer to payment or connecting them with their parts specialist.

***

## Flow Overview

The flow validates that the customer owns the quote and then provides a clear status update with guided follow-up options.

***

## 1. Identifying the Quote Reference

The chatbot begins by checking the customer’s message for a recognisable quote pattern.

#### If No Quote Reference Is Found

The chatbot asks the customer to manually enter their quote number before continuing.

***

## 2. Verifying Customer Identity

#### ✔ Logged-In Customers

The chatbot automatically retrieves their email.

#### ✔ Not Logged In

The chatbot requests the customer’s email address and validates it against the ERP system.

#### ❌ If Email Cannot Be Verified

* The chatbot asks the customer to try again
* After repeated failures, the customer is directed to support

This ensures the quote being checked belongs to the correct customer.

***

## 3. Retrieving & Evaluating Quote Status

Once the customer is verified, the chatbot retrieves the quote from the ERP system and confirms it is linked to their account.

#### ✔ Multiple Quotes Found

If the customer has several recent quotes, they select which one they wish to review.

***

#### The chatbot then identifies the quote status:

***

### A. Quote Is Still Valid

The chatbot confirms the quote is active and offers:

> “Would you like to proceed with payment for this quote?”

#### If Customer Accepts

They are redirected to the **Total Balance Due** flow.

#### If Customer Declines

The conversation ends.

***

### B. Quote Has Been Converted Into a Sale

The chatbot informs the customer that:

* The quote has already been processed into an order
* They can choose to check another quote or end the conversation

***

### C. Quote Is Older Than 30 Days

The chatbot warns:

> “This quote may no longer be valid.”

The customer is offered the option to contact their parts specialist for confirmation or an updated quote.

***

## 4. Contacting the Parts Specialist for Expired Quotes

For quotes older than 30 days:

* The chatbot retrieves the salesperson’s name and email
* It generates an email requesting confirmation of the quote’s validity
* The customer is informed:

> “Your parts specialist will follow up with you directly with an update.”

This ensures proper escalation when manual review is required.

***

