# Tracking Number Retrieval

### Category

**Post-Sale Information**

### Summary

This flow enables customers to retrieve tracking information for orders that have already been shipped. The chatbot verifies customer identity, locates recently completed shipments, and provides tracking numbers along with direct carrier links. If no shipment is found, the system checks the order’s processing status, estimated dispatch date, and any supplier delays. For customers with multiple orders, the chatbot allows easy selection of the relevant one.

***

## Flow Overview

The flow begins by identifying the customer, finding their recent orders, and determining whether a shipment has occurred. It then provides a tracking number or a real-time order status update.

***

## 1. Customer Identification and Order Lookup

#### Logged-In Customer

If the user is authenticated on the website, their email address is prefilled.

#### Not Logged In

The chatbot requests the user’s email and checks the database system for matching orders.

#### If No Orders Are Found

* The chatbot asks the customer to try entering their email again
* After multiple failed attempts, the user is directed to customer support

***

## 2. Searching for Shipped Orders

The chatbot queries the database for orders that:

* Have a “Completed” status
* Were shipped within the last 90 days

#### Possible outcomes:

A. One Shipped Order Found

The chatbot retrieves the associated tracking number automatically.

B. Multiple Shipped Orders Found

The chatbot displays a list of shipped orders and asks:

> “Which order would you like tracking details for?”

***

## 3. Providing the Tracking Number

If the selected order includes a tracking number, the chatbot provides:

* **Order number**
* **Shipping date** (displayed as “today” if it matches the current date)
* **Tracking number**
* **Direct tracking link** (based on carrier: DHL, FedEx, UPS, etc.)

This gives the customer immediate visibility into their shipment status.

***

## 4. Checking Order Status (If Not Yet Shipped)

If no completed shipments are found, the chatbot reviews the order’s current state:

#### Order in Progress

The chatbot retrieves and displays the estimated dispatch date.

#### Order Delayed

If the dispatch date has passed and no shipment has occurred, the chatbot informs the customer that:

* The supplier is being chased for a new update
* A revised estimate will be shared as soon as available

***

## 5. Handling Multi-Part Orders

For orders containing multiple items, the chatbot checks each part individually:

#### Some Items In Stock

The chatbot offers:

> “Would you like us to ship the in-stock items now?”

This links to the **“**[**Splitting Orders by Availability**](splitting-orders-by-availability.md)**”** flow.

#### No Items In Stock

The chatbot provides a breakdown of each item's estimated arrival time, allowing the customer to understand the full order timeline.

***

## 6. Offering to Check Another Order

After delivering tracking details or order status updates, the chatbot asks:

> “Would you like to check another order?”

* **If Yes** → The flow restarts
* **If No** → The conversation ends gracefully

***

