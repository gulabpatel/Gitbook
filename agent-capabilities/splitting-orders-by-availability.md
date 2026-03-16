# Splitting Orders by Availability

### Category

**Post-Sale Information**

### Summary

This flow enables customers to request the immediate shipment of items within their order that are currently in stock. The chatbot verifies the customer’s identity, checks item-level stock statuses, and, if eligible, submits a dispatch request to your dispatch team. When no in-stock items are available, the chatbot provides expected delivery dates and continues guiding the customer appropriately. The process supports multi-order customers and ensures timely manual follow-up when needed.

***

## Flow Overview

The flow determines whether any items from the customer’s existing order are ready for dispatch. When eligible parts are found, the chatbot facilitates a partial shipment request.

***

## 1. Identifying the Customer’s Intent

The chatbot begins by confirming the type of inquiry:

* **Existing Order:** Request to ship available, in-stock items now
* **New Order:** The user is redirected to the stock availability flow

This ensures the conversation moves down the appropriate branch.

***

## 2. Customer Verification & Order Retrieval

#### ✔ Logged-In Customers

The customer's email is already known.

#### ✔ Not Logged In

The chatbot requests the customer’s email and checks the ERP system.

#### ❌ If No Matching Orders

* The customer is asked to re-enter their email
* After multiple unsuccessful attempts, they are directed to support

This ensures secure order access before proceeding.

***

## 3. Checking Item-Level Stock Status

The chatbot retrieves the order and classifies each item into one of several categories:

#### **In Stock**

Allocated and ready to dispatch immediately.

#### **Not In Stock**

Backordered items or items awaiting supplier stock (with estimated arrival dates).

#### **Dispatch In Process**

Items already being packed or prepared for shipment.

#### **Already Shipped**

Items with completed dispatch and tracking.

#### **Cancelled**

Items that have been removed from the order.

#### ❌ No In-Stock Items

If no items are available for immediate dispatch, the chatbot provides:

* the The estimated arrival date(s) for pending items
* Next steps for when stock becomes available

***

## 4. Offering Partial Shipment

If the order contains **in-stock items**, the chatbot informs the customer that:

* These items can be shipped immediately
* Additional charges may apply for splitting the shipment

#### The customer is then asked:

> “Would you like us to ship the in-stock items now?”

#### Possible outcomes:

**Customer Accepts**

The chatbot prepares a request to the Operations Team.

**Customer Declines**

The conversation ends gracefully.

***

## 5. Request Submission to Operations

Upon customer approval, the chatbot automatically prepares and sends a request email to your dispatch team.

The request includes:

* Order reference number
* Confirmation that the customer approved partial shipment
* A reminder about potential additional charges for splitting shipments

After submission, the chatbot confirms:

> “Your request has been shared with our Dispatch Team. They will process it shortly.”

***

## 6. Handling Customers With Multiple Orders

If a customer has more than one active order:

* The chatbot displays a list of orders
* The user selects which order they want partial shipment for
* The flow continues with item-level stock checks and the shipment request process

This ensures correctness and prevents confusion when multiple orders exist.

***

