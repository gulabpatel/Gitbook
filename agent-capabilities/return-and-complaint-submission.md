# Return and Complaint Submission

### Category

**Post-Sale Information**

### Summary

This flow handles two major post-sale customer needs:

1. Submitting a service-related complaint
2. Initiating a return request for purchased items

The chatbot first determines the nature of the issue, complaint, or return, and then follows the appropriate branch. Each branch collects the necessary information and forwards the request to the correct internal team for further processing.

***

## Flow Overview

The system categorizes the customer’s input, confirms the type of issue, and guides them through either a structured complaint submission or a return initiation process.

***

## 1. Classifying the Customer’s Request

The chatbot analyzes the customer’s message and determines whether it relates to:

* **A complaint:** delivery delays, courier issues, website problems, customer service dissatisfaction, etc.
* **A return:** damaged goods, incorrect items, warranty claims, or unwanted items

The customer then confirms the chosen category before proceeding.

***

## Complaint Branch

### 2. Collecting Complaint Details

The chatbot asks the customer to categorize the nature of the issue:

* Customer service issue
* Lead time or delay concern
* Courier-related issue (damage, loss, customs delay, etc.)
* Website issue (pricing mismatch, errors, bugs, poor experience)
* Something else

This ensures clear routing to the appropriate internal team.

***

### 3. Gathering Customer Information

To process the complaint, the chatbot collects:

* Customer email address
* Phone number (optional)
* Relevant reference numbers (sales, shipment, quotation, credit note, etc.)
* Free-text description of the issue
* Preferred response method (email or phone)
* Additional details (optional)

This gives the internal team a complete record of the customer’s concern.

***

### 4. Submitting the Complaint

Once the details are captured, the chatbot:

* Generates an email containing all complaint details
* Sends it to the appropriate management team
* Confirms to the customer that their complaint has been logged

This ensures timely review and follow-up.

***

## Return Branch

### 1. Verifying the Customer’s Order

The chatbot checks if the user is logged in:

* **Logged-in customers:** order details are retrieved automatically
* **Not logged in:** the chatbot requests and validates the email against the ERP

If no matching order is found, the user is advised to contact support.

***

### 2. Identifying Eligible Orders

The system retrieves completed orders from the last 90 days (or a return window specified by you).

* If multiple eligible orders exist, the customer selects one
* If none are found, the chatbot informs the customer and suggests support intervention

***

### 3. Selecting Items for Return

The chatbot displays all items from the selected order:

* Customers may choose all items or specific items
* They can also specify quantities for partial returns

This ensures accurate return processing.

***

### 4. Capturing the Return Reason

The chatbot collects the return reason:

* No longer needed
* Incorrect item supplied
* Damaged upon arrival
* Warranty claim
* Something else (with a free-text explanation)

If detailed information is required, for example, for warranty claims, the chatbot collects additional notes or photos where applicable.

***

### 5. Submitting the Return Request

After collecting all relevant details, the chatbot:

* Generates an email to your customer service team
* Includes:
  * Order reference
  * Items being returned (with quantities)
  * Return reason
  * Additional customer notes

The customer is then informed that the request has been forwarded for processing.

***

