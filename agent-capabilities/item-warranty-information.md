# Item Warranty Information

### Category

**Pre-Sale Information**

### Summary

This flow provides customers with accurate warranty information for a specific part based on the brand, item number, and customer type (retail or business). The chatbot retrieves manufacturer warranty details from the ERP system and presents a concise, easy-to-understand summary. When the policy cannot be automatically determined, the chatbot escalates the inquiry to your sales team for expert clarification.

***

## Flow Overview

The flow identifies the correct part, determines customer type, retrieves the relevant warranty terms, and provides tailored guidance based on stored policies. Special handling is included for aftermarket exhaust systems.

***

## 1. Identifying the Part for Warranty Inquiry

#### When the Customer Is on a Part Page

The chatbot automatically extracts:

* Brand
* Item number

#### When the Customer Is Not on a Part Page

The chatbot prompts the user to:

* Select the brand
* Enter the item number manually

This ensures that the warranty lookup always begins with precise part identification.

***

## 2. Determining Customer Type

Warranty terms differ for private and business buyers, so the chatbot asks whether the customer is:

* A private individual (personal purchase)
* A business customer (commercial use)

The selected customer type drives how the warranty policy is summarized.

***

## 3. Retrieving & Presenting the Warranty Policy

The chatbot searches your ERP for stored manufacturer warranty terms. Based on customer type, it provides a tailored summary.

The response generated is entirely based on your terms and conditions, and the type of item the customer is enquiring about.

***

## 4. Offering Additional Assistance

The chatbot asks:

> “Does this answer your question, or would you like more information from our sales team?”

If the customer requests further help, the chatbot collects:

* Email address
* Any additional details about the warranty concern

It then prepares and sends an inquiry to your sales team for manual follow-up.

***

