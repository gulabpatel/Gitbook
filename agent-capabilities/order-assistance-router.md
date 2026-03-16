# Order Assistance Router

### Category

**Pre- and Post-Sale Information**

### Summary

This flow serves as the primary decision-making hub for customers seeking assistance with either new orders (pre-sale) or existing orders (post-sale). It intelligently identifies the customer’s request, routes them to an appropriate self-service flow, or collects the necessary details to escalate the inquiry to Customer Service when automation is insufficient. The flow improves navigation, reduces manual workload, and ensures customers reach the correct support path quickly.

***

## Flow Overview

The flow distinguishes between pre-sale and post-sale inquiries and provides structured options for customers to proceed. It integrates both automated flows and a smooth escalation mechanism for complex requests.

***

## 1. Identifying the Customer’s Request Type

The chatbot begins by asking whether the customer wants help with:

* An existing order (post-sale)
* A new order they are planning to place (pre-sale)

This classification determines the next set of available support options.

***

## 2. Offering Self-Service Support Options

Once the request type is known, the chatbot displays context-specific quick-action buttons.

#### **Existing Order Options**

* Check order status
* Get tracking information
* Ship in-stock items first
* Request a return or cancellation
* Check the outstanding balance

#### **New Order Options**

* Check part fitment
* Confirm stock availability
* Check lead time for non-stocked parts
* Request a quote
* Check shipping costs

These options streamline access to the most common inquiries and reduce customer effort.

***

## 3. Routing to Automated Flows or Escalation

The chatbot evaluates the customer’s selection:

#### ✔ If the request matches an existing automated flow

The customer is seamlessly redirected to that flow (e.g., tracking, compatibility, stock check, shipping costs, etc.).

#### ❌ If no matching flow exists

The chatbot moves into an escalation mode to collect more details for manual handling.

This ensures every customer request is handled, whether automated or through human intervention.

***

## 4. Collecting Information for Escalation

If the chatbot cannot fully resolve the customer’s inquiry, it gathers essential details to forward the request to your customer service department.

#### Information collected:

* Customer email address
* Order reference number (if relevant)
* Additional context or clarification from the customer

#### The chatbot then:

* Prepares an email to your customer service department summarizing the inquiry
* Confirms with the customer that their request has been forwarded
* Provides reassurance that the customer service team will follow up

This blends automation with human support when required.

***

## 5. Handling Return & Cancellation Requests

Return and cancellation requests can be new or ongoing. Therefore, the chatbot clarifies:

#### ✔ Existing Request

The customer is directed to the appropriate flow to check the status of a previously submitted return/cancellation.

#### ✔ New Request

The chatbot initiates the return or cancellation submission process.

This approach reduces confusion and provides accurate guidance depending on the customer’s scenario.

***

## 6. Final Confirmation

After providing information, redirecting to a flow, or handling escalation, the chatbot asks:

> “Did this answer your question, or do you still need help?”

#### If the customer still needs help

They can request manual assistance.

#### If they are satisfied

The conversation ends.

***

