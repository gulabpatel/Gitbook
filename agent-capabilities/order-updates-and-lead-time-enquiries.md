# Order Updates and Lead Time Enquiries

### Category

**Pre- and Post-Sale Information**

### Summary

This flow helps customers quickly determine delivery timelines for:

* A part they intend to purchase (**pre-sale inquiry**), or
* An order they have already placed (**post-sale inquiry**)

The flow checks real-time stock availability, lead times, order status, supplier delays, warehouse cutoff times, and shipping details. It ensures customers always receive accurate, actionable delivery information.

***

## Flow Overview

The flow begins by identifying whether the user is asking about a new purchase or an existing order.\
From here, the system branches into two paths:

1. **Pre-Sale Branch:** Delivery time for the part the customer wants to buy
2. **Post-Sale Branch:** Delivery time for an existing order

***

## Pre-Sale Branch (Before Purchase)

1.  Identifying the Part

    The chatbot determines the part being referenced in one of two ways:<br>

    A. User Is on a Part Page\
    The system automatically extracts:

    * Brand
    * Item number<br>

    B. User Is Not on a Part Page\
    The chatbot prompts the user to provide:

    * Brand&#x20;
    * Item number (entered manually)

***

### 2. Checking Stock & Delivery Estimates

Once this information is gathered, we query your order management system to determine:

#### ✔ In-Stock Items

The estimate given will depend on the shipment cut-off times you provide, for example:

* **Before 3 PM** → Ships the same working day
* **3 PM–5 PM** → May ship same day or next working day
* **After 5 PM** → Ships the next working day

A clear delivery expectation is presented to the customer.

#### ❌ Out-of-Stock Items

The chatbot retrieves brand-specific lead times, e.g.:

* **Ferrari:** 12–14 working days
* **Bentley:** Brand-specific ranges
* etc.

#### ⚠ Warning Cases

If the ERP system indicates delays or restrictions (e.g., supplier issues), the chatbot:

* Displays the warning
* Advises the customer to contact the parts department

***

### 3. Add to Basket

If delivery information is available, the chatbot asks:

> “Would you like to add this to your basket?”

* **If Yes** → The part is added to the basket, and confirmation is shown.
* **If No** → The flow ends smoothly.

***

## Post-Sale Branch (Existing Orders)

### 1. Identifying the Customer & Their Order

If a customer is logged in, the email is pre-filled.

If not:

1. We check if the client is logged in to your website via API
2. The ERP is queried for matching orders
3. If no orders are found:
   * It asks the user to retry
   * After repeated failures, the user is directed to customer support

***

### 2. Retrieving Order Status

The chatbot obtains the current order stage:

#### ✔ Order Shipped

* Provides the shipping date
* Retrieves the tracking number
* Displays a clickable tracking link

#### 🕒 Order Processing

* Retrieves the estimated dispatch date
* Communicates any pending internal steps

#### ⚠ Supplier Delays

If the ERP indicates a delay:

* The chatbot retrieves the updated expected arrival
* The customer is informed transparently

***

### 3. Handling Multi-Item Orders

For orders containing multiple items:

* Each item is checked individually
* Items in stock can be shipped separately (linked to "[Splitting Orders by Availability](splitting-orders-by-availability.md)” flow)
* A structured table is displayed showing:
  * Part number
  * Status
  * Dispatch ETA
  * Delay notes

***

### 4. Checking Another Order

If the customer has multiple orders:

* A list is presented
* The customer can select which one they want to check
* The flow ends once they are satisfied

***



