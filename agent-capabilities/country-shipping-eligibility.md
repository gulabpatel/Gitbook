# Country Shipping Eligibility

### Category

**Pre-Sale Information**

### Summary

This flow helps customers determine whether you can ship to a specific country or region. The chatbot uses AI to identify the destination country from the customer’s message and checks current shipping policies, courier restrictions, and international sanctions. When shipping is restricted or partially available, the chatbot provides clear explanations and offers alternative next steps.

***

## Flow Overview

The flow extracts the destination, validates shipping eligibility, and communicates restrictions or available options clearly and professionally.

***

## 1. Identifying the Customer’s Destination

#### AI Country Extraction

The chatbot analyzes the customer’s query and attempts to identify the destination country automatically.

Examples:

* “Do you ship to Georgia?” → Ambiguous
* “Can you deliver to the UAE?” → Clear
* “Shipping to the Republic of Congo” → Possible confusion with DR Congo

#### Handling Ambiguous or Dual-Meaning Locations

If the system detects multiple possibilities (e.g., _Georgia_: U.S. state vs. European country), the chatbot asks the customer to clarify.

After receiving clarification:

* The AI re-evaluates the information
* The country is identified with higher accuracy

#### If the Destination Cannot Be Determined

If the location remains unclear after attempts:

* The chatbot informs the customer
* Suggests escalating the query to your sales team for manual assistance

This ensures no incorrect or misleading answers are provided.

***

## 2. Checking Shipping Restrictions

Once the country is confirmed, the chatbot checks the list of restricted countries provided by you, and responds according to whether that country is on the list, and the restriction reason determined by you.

***

## 3. Delivering the Response to the Customer

#### ✔ Shipping Available

If the location is eligible, the chatbot confirms:

> “Yes, we can ship to your location.”

The conversation continues only if the customer has further questions.

***

#### ❌ Shipping Not Available

If shipping is not possible, the chatbot provides a clear explanation based on the type of restriction, for example:

* **Sanctions** → “Due to international sanctions, we cannot ship to this country.”
* **Courier Restrictions** → “Our couriers have suspended services to this region.”
* **Regional Uncertainty** → “Delivery may vary by region; please contact our support team.”

The chatbot then offers appropriate alternatives, such as contacting your sales team.

***

