# Quote Request Collector

### Category

**Pre-Sale Information**

### Summary

This flow enables customers to request a price quote for any part they are interested in. The chatbot determines whether the user is viewing a specific part, retrieves marquee and part number details, and either provides an automated cost estimate or forwards the request to the sales team for a personalized quote. For open-ended or vague inquiries, an AI-powered parser extracts relevant information to identify the correct part. This ensures a streamlined, accurate quoting process for all customer scenarios.

***

## Flow Overview

The flow identifies the part the customer wants, determines their location for shipping cost accuracy, and then either provides an instant estimate or prepares a formal quote request for the sales team.

***

## 1. Identifying the Customer’s Context

#### If the Customer Is Viewing a Part Page

The chatbot automatically captures:

* Brand
* Item number

This reduces friction and speeds up the quoting process.

#### If the Customer Is Not on a Part Page

The chatbot prompts the user to provide:

* The brand
* The item number

If the user does not know the item number, the chatbot guides them to:

* Use interactive diagrams (where available)
* Describe the item so the system can help identify it

***

## 2. Determining the Customer’s Location

The customer’s country is required to calculate shipping costs.

#### If Location Is Detectable

The chatbot infers the country using IP-based geo-detection and asks the customer to confirm.

#### If Location Cannot Be Detected

The chatbot asks the customer to enter their country manually.

This ensures estimates reflect correct shipping rules and pricing.

***

## 3. Quick Estimate vs. Tailored Quote

The chatbot asks the customer:

> “Would you like an instant estimate or a tailored quote from our sales team?”

#### Option A: Instant Estimated Cost

The chatbot directs the user to the checkout process, where they can view:

* Item price
* Shipping estimate
* Total cost

This is ideal for straightforward, in-stock items.

#### Option B: Tailored Quote from Sales

The chatbot collects additional details:

* Short description of the request
* Unique identifiers (optional, but improves accuracy)
* Additional notes or preferences
* Customer’s email (if not already known)

This prepares the sales team to generate a precise, personalized quote.

***

## 4. Sending the Quote Request to the Sales Team

The chatbot formats the full request and emails it to your sales team.

The email includes:

* Customer email
* Customer country
* Brand and item number(s)
* Unique identifiers (if provided)
* Additional customer notes
* Extracted item details (if identified via AI)

The chatbot then confirms:

> “Your quote request has been sent. Our sales team will contact you shortly.”

***

## 5. AI-Powered Inquiry Parsing (For Open-Ended Requests)

Customers often ask questions without any structured item details.\
In these cases, the chatbot uses AI to:

#### ✔ Extract key details

* Brand
* Model/unique identifers (if mentioned)
* Item description

#### ✔ Identify possible part numbers

Using internal elastic search, the system locates up to five matching parts and displays them for selection.

#### ✔ If a Match Is Selected

The flow continues with accurate marque and part number information.

#### ✔ If No Matches Are Found

The chatbot collects more details and forwards the inquiry to the sales team for manual handling.

This ensures even vague questions lead to a smooth quoting experience.

***

