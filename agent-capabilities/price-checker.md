# Price Checker

### Category

**Pre-Sale Information**

### Summary

This flow allows customers to quickly check the price of a specific item in their preferred currency. The chatbot automatically detects whether the customer is viewing an item page, retrieves live pricing via API, and presents clear pricing information. When the customer can't find an item page or pricing is unavailable, the chatbot uses AI-powered search assistance or escalates the request to your sales team for a manual quote.

***

## Flow Overview

The flow adapts to customer context, supports both direct item-number queries and descriptive searches, and provides fallbacks when automated pricing data is unavailable.

***

## 1. Identifying the Customer’s Context

#### When the Customer Is Viewing a Item Page

The chatbot automatically captures:

* Brand
* Item number

No user input is required, providing a seamless experience.

#### When the Customer Is Not on an Item Page

The chatbot requests:

* Selection of the brand
* Manual entry of the item number

This ensures accurate pricing lookup when no product page context exists.

***

## 2. Fetching the Item Price

The chatbot queries the front-end API using the customer’s:

* Selected or detected brand
* Item number
* Chosen currency (if applicable)

#### If a Price Is Found

The chatbot displays a clear, user-friendly message:

> “The price for **{brand} {item}** is **{price}**.”

The user is then given the option:

* Add the item to the basket, or
* Continue browsing

#### Supports Multi-Currency Pricing

The price is always returned in the user’s selected website currency (GBP, EUR, USD, etc.).

***

## 3. Handling Unknown Item Numbers or Missing Prices

### **A. Customer Does Not Know the Item Number**

When the customer can't find the correct product page, the chatbot:

1. type/keywordsAsks for a simple description of the item
2. Uses AI to extract:
   * Brand
   * Item type/keywords
3. Performs a search in your product database
4. Returns up to five matching items

#### Customer Options

* Select the correct item from the search results
* Retry with a manual item number
* Indicate that none of the options match

***

### **B. Item Price Not Available**

If the API returns no price, the chatbot:

1. Informs the customer that pricing could not be retrieved
2. Redirects to the "Quote Request Collector” flow
3. Initiates a manual quote request to your sales team

***

## 4. Offering to Check Another Part

After displaying the price or initiating a manual quote, the chatbot asks:

> “Would you like to check another item?”

* **If Yes:** The flow restarts
* **If No:** The session ends

***
