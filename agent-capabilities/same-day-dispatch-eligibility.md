# Same-Day Dispatch Eligibility

### Category

**Pre- and Post-Sale Information**

### Summary

This flow enables customers to request same-day dispatch—either for a new purchase or for in-stock items from an existing order. The chatbot determines which scenario applies, checks stock availability in real time, evaluates dispatch eligibility based on warehouse cut-off times, and either directs the customer to checkout or submits a manual request to the Operations Team. Clear guidance is provided throughout, including lead times, potential delays, and any applicable charges.

***

## Flow Overview

The flow splits into two distinct paths depending on whether the customer is asking about a new part or an existing order. Each path ensures accurate stock validation and dispatch feasibility before offering next steps.

***

## 1. Identifying the Customer’s Request

The chatbot begins by clarifying whether the customer is asking about:

* **A New Order** → Can this part be dispatched today?
* **An Existing Order** → Can my in-stock items be shipped today?

This ensures the conversation follows the correct branch.

***

## NEW ORDER BRANCH

### 2. Checking Part Availability

The chatbot determines the part details through one of two methods:

#### Automatically (if on a part page)

* Marque
* Part number

#### Manually (if not on a part page)

The chatbot asks the customer to select:

* A marque
* A part number

This guarantees accurate ERP lookup.

***

### 3. Determining Stock & Dispatch Eligibility

The chatbot retrieves the part’s stock status and evaluates dispatch timing based on the current GMT time, and the opening hours and shipping cut-offs that you specify, for example:

#### **If the part is in stock:**

* **Before 3 PM** → Guaranteed same-day dispatch
* **3–5 PM** → Same-day possible, next working day likely
* **After 5 PM** → Next working day dispatch

#### **If the part is out of stock:**

* The chatbot provides an estimated lead time
* The customer is asked whether they’d like to add the item to their basket

#### **If a part has supplier warnings:**

The chatbot advises the customer to contact your sales team for clarification.

***

### 4. Finalizing the Request

The chatbot asks:

> “Would you like to proceed with this item?”

#### If Yes

The customer is directed to add the item to their basket.

#### If No

The flow ends gracefully.

***

## EXISTING ORDER BRANCH

### 2. Identifying the Customer & Their Order

#### Logged-In Customers

Email is automatically recognized.

#### Not Logged In

The chatbot asks for the customer’s email and checks ERP data.

#### If No Matching Orders

After reasonable attempts, the chatbot recommends contacting support.

***

### 3. Checking for In-Stock Items

The chatbot reviews all unshipped orders and checks each item’s status.

#### Possible outcomes:

**A. Multiple Orders With In-Stock Parts**

The customer selects the order they want shipped today.

**B. No In-Stock Items Found**

The chatbot informs the customer and provides updated estimated delivery dates.

***

### 4. Requesting Same-Day Shipment

If in-stock items exist, the chatbot explains:

* Same-day dispatch is possible (subject to warehouse hours)
* Additional charges may apply, though usually shipment is processed at no extra cost
* If any charge applies, the operations team will confirm before dispatch

The customer is then asked:

> “Would you like us to ship these in-stock items today?”

***

### 5. Processing the Request

If the customer agrees:

* The chatbot sends a request to your dispatch team
* The request includes the order reference and confirmation of customer approval
* The customer is notified that the dispatch team will process their request shortly

This ensures smooth handover between automated handling and operational fulfilment.

***

