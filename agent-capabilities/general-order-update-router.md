# General Order Update Router

### Category

**Pre- and Post-Sale Information**

### Summary

This flow acts as a central hub for customers requesting updates of any kind. The chatbot identifies the nature of the customer’s query and routes them to the correct automated flow—such as delivery updates, tracking numbers, returns, cancellations, or partial shipment requests. When an automated response is not available, the chatbot collects relevant details and escalates the inquiry to your customer service team.

***

## 1. Identifying the Customer’s Update Request

The chatbot begins by asking the customer:

> “What would you like an update on?”

The customer can choose from:

* An order I’ve already placed
* A cancellation, return, or refund
* I want my tracking number
* Something else

This allows the system to determine the correct path with minimal user effort.

***

## 2. Routing to Existing Automated Flows

Based on the customer’s selection, the chatbot redirects them to the appropriate existing flow.

#### Delivery Time / Order Status

If the customer wants an update on an existing order, the chatbot routes them to the **Delivery Time Flow**, which provides real-time delivery or lead-time information.

#### Tracking Number

If the request is for tracking details, the chatbot sends the customer to the **Tracking Number Flow**.

#### Ship In-Stock Items Separately

If the customer asks whether in-stock items can be shipped ahead of backordered items, the chatbot:

1. Performs a brief stock availability check
2. Redirects to the **Ship In-Stock Parts** subflow

#### Returns, Cancellations, or Refunds

If the customer selects a return, cancellation, or refund, the chatbot asks:

> “Which one would you like an update on?”

Then redirects them to the correct dedicated flow:

* Returns Flow
* Cancellations Flow
* Refunds Flow

#### Something Else

If the customer’s request does not match any predefined category, the chatbot initiates an escalation.

***

## 3. Handling “Something Else” — Escalation to Customer Service

When the chatbot cannot provide an automated answer, it gathers all relevant information for manual review.

#### Information Collected:

* Customer’s email address
* Reference numbers, if applicable
  * Order number
  * Quote number
  * Cancellation or return reference
* Type of update needed (free-text explanation)
* Additional details to help resolve the request

After gathering all necessary information, the chatbot:

* Generates a structured email to your customer service team
* Includes all customer-provided details
* Requests that the customer service team review and respond

The customer is then informed:

> “Thanks — I’ve sent your request to our customer service team. They will get back to you as soon as possible.”

***

