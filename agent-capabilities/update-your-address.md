# Update Your Address

### Category

**Pre- and Post-Sale Information**

### Summary

This flow helps customers determine whether their order can be shipped to an address different from the billing address. The process varies depending on whether the customer is asking about a new purchase (pre-sale) or an existing order (post-sale).

The chatbot evaluates key factors such as customer history, payment method, location, and fraud-screening flags before confirming whether an address change is permitted. When restrictions apply, the chatbot guides the customer through verification or escalates the case to customer service.

***

## Flow Overview

The flow identifies the customer’s scenario, checks eligibility for alternative shipping addresses, and manages fraud-screening requirements when necessary.

***

## 1. Determining the Type of Inquiry

The flow begins by asking whether the customer is asking about:

* A new purchase (shipping a part they intend to buy)
* An existing order (modifying the address after purchase)

This ensures the logic follows the correct branch.

***

## 2. Handling Pre-Sale Inquiries (New Orders)

#### A. Checking Customer Order History

If the customer has placed orders with us before:

* Shipping to a different address is generally allowed.

If this is the customer’s first order, the chatbot collects additional information.

#### B. Checking Customer Location

The chatbot tailors the response based on the customer’s country:

**United States & Canada**

* PayPal: Shipping to any address is allowed.
* Credit/Debit Cards: May require additional verification depending on risk signals.

**Customers in Other Regions**

The chatbot provides guidance based on:

* Local risk patterns
* Payment method
* Fraud-screening considerations

This helps set expectations before checkout.

***

## 3. Handling Post-Sale Inquiries (Existing Orders)

### A. Customer & Order Identification

* If logged in, customer details are pre-filled.
* If not, the chatbot requests the customer's email and checks the ERP.
* If no matching orders are found, the customer is asked to try again.
* After repeated failures, the customer is directed to support.

***

### B. Checking for Fraud-Screening Flags

The chatbot looks for pending quotes or orders that have been flagged for:

* Address mismatch
* High-risk billing/shipping combinations

If any are found:

* The customer sees the affected order(s) and selects one to proceed.
* If no pending quotes exist, the chatbot assumes the inquiry relates to a completed order.

***

### C. Resolving Address Mismatch Issues

If an order is on hold due to an address mismatch, the chatbot presents two resolution options:

#### **Option 1: Identity Verification**

Customer must email:

* A printed and signed authorization letter
* Front and back of the payment card
* A valid ID (passport or driver’s license)

#### **Option 2: Change Shipping Address to Billing Address**

The chatbot generates an email request to customer service to update the order accordingly.

***

### D. Fraud Screening for Address Changes

The chatbot checks whether the order was processed using **3D Secure authentication**.

#### ✔ If 3D Secure was used

* The system looks for **at least one past completed order**.
* If found, the address can be updated.
* If this is the customer’s first order, address changes are not permitted.

#### ✖ If 3D Secure was not used

* Address changes are restricted to protect against fraud.

***

### E. Address Change Process

If the customer is eligible to update the shipping address:

1. The chatbot asks the user to enter the new shipping address.
2. The system generates an email to customer service to process the update.
3. The chatbot confirms that the request is in progress and the team will handle the change.

***

## 4. Escalation to a Human Agent

At any point in the flow, the customer can request to speak with a human agent.\
This ensures a smooth handover for complex or sensitive cases.

***
