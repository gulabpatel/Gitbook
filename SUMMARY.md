# Table of contents

* [Platform Overview](README.md)
  * [Quick Start Guide](platform-overview/quick-start-guide.md)
* [Agent Capabilities](agent-capabilities/README.md)
  * [Order Updates and Lead Time Enquiries](agent-capabilities/order-updates-and-lead-time-enquiries.md)
  * [Tracking Number Retrieval](agent-capabilities/tracking-number-retrieval.md)
  * [Splitting Orders by Availability](agent-capabilities/splitting-orders-by-availability.md)
  * [Quote Request Collector](agent-capabilities/quote-request-collector.md)
  * [Quote Validity Check](agent-capabilities/quote-validity-check.md)
  * [Price Checker](agent-capabilities/price-checker.md)
  * [Shipping Cost Estimates](agent-capabilities/shipping-cost-estimates.md)
  * [Invoice Retrieval](agent-capabilities/invoice-retrieval.md)
  * [Country Shipping Eligibility](agent-capabilities/country-shipping-eligibility.md)
  * [Item Warranty Information](agent-capabilities/item-warranty-information.md)
  * [Update Your Address](agent-capabilities/update-your-address.md)
  * [Return and Complaint Submission](agent-capabilities/return-and-complaint-submission.md)
  * [Same-Day Dispatch Eligibility](agent-capabilities/same-day-dispatch-eligibility.md)
  * [General Order Update Router](agent-capabilities/general-order-update-router.md)
  * [Order Assistance Router](agent-capabilities/order-assistance-router.md)
* [Integration Guides](integration-guides/README.md)
  * [Authentication and Security](integration-guides/authentication-and-security.md)
  * [Client-Side Integration](integration-guides/client-side-integration.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      downloadLink: false
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: integrationguide
    ```
* [Fulfillment API Reference](fulfillment-api-reference/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: false
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: apireference
    ```
* [Need Help 💬](need-help.md)
