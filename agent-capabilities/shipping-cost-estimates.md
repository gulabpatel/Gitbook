# Shipping Cost Estimates

### Category

**Pre-Sale Information**

### Summary

This flow enables customers to obtain an accurate, real-time shipping cost estimate based on the parts they intend to purchase and their delivery address. The chatbot identifies whether the customer has items in their basket or is requesting shipping information for a specific part, retrieves or collects the delivery address, validates the destination country, and queries the ERP system for a precise shipping quote. If the customer chooses to continue, the chatbot updates their cart with the shipping cost and directs them to checkout.

***

## Flow Overview

The flow guides customers through confirming their parts, providing address details, validating the shipping destination, and receiving an ERP-calculated shipping estimate.

***

## 1. Identifying the Customer’s Context

The chatbot evaluates the situation by checking:

* Is the customer logged in? (to retrieve saved address details)
* Does the customer have items in their basket?
* Is the customer viewing a specific item page?

This determines whether the estimate should be based on basket contents or a single part.

***

## 2. Checking for Parts in the Basket

#### Basket Contains Items

The chatbot asks:

> “Would you like a shipping estimate for the items in your basket?”

#### No Items in the Basket

The chatbot instead asks whether the customer wants a quote for the specific item they are viewing (or to manually specify an item number).

This ensures the correct item list is used for the estimate.

***

## 3. Gathering Address Details

#### Logged-In Customers

The chatbot attempts to pull existing shipping details:

* Street
* City
* Postal code
* Country

#### Not Logged In / Missing Address

The chatbot asks the customer to enter their full shipping address.

#### Invalid or Incomplete Address

If the address is missing key information or is not recognized, the chatbot requests the customer to re-enter it in the correct format.

This ensures accuracy before proceeding to shipping calculation.

***

## 4. Validating the Shipping Destination

Once the address is available, the chatbot verifies whether shipping is permitted to the identified country:

* Banned or restricted country:\
  The chatbot informs the customer that shipping is not available and ends the flow.
* Eligible country:\
  The flow continues with cost estimation.

***

## 5. Calculating the Shipping Cost (ERP Integration)

The chatbot collects the data required by your ERP:

* Parts to be shipped (basket items or manually specified part)
* Full shipping address
* Currency context (GBP, EUR, USD, etc.)

The ERP shipping cost API returns:

* A precise shipping amount
* Properly formatted currency (e.g., €212.40, £189.01, $74.00)

***

## 6. Providing the Shipping Cost Estimate

The chatbot displays:

* The estimated shipping cost
* Any applicable currency markup
* A clear call-to-action

Then asks:

> “Would you like to proceed with this order?”

***

## 7. Updating the Cart & Redirecting to Checkout

#### ✔ Customer Accepts

* Shipping cost is added to the cart
* The user is redirected to the checkout page

#### ❌ Customer Declines

* The conversation ends politely

***

