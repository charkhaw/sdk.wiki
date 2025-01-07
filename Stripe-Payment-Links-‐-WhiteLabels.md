## Stripe Payment Links Integration for Whitelabels in SystemAdmin

### Overview
This document outlines the integration of Stripe payment links into SystemAdmin's Whitelabel Management tool. The goal is to simplify payment collection, improve tracking, and automate whitelabel activation based on payment status.

### Goals
1. **Payment Link Generation:** Allow admins to create Stripe payment links within the Whitelabel Management tool.
2. **Automated Activation:** Activate whitelabels automatically after successful payments.
3. **Payment Tracking:** Maintain records of payments and customer data for each whitelabel.

### High-Level Plan

#### 1. Database Updates
- Add `paymentData` and `isPaid` columns to the `whitelabels` table for storing payment details and status.

#### 2. Backend Changes
- Implement endpoints for:
  - Generating payment links.
  - Handling Stripe webhook events to update payment and activation status.

#### 3. Frontend Updates
- Add UI components for generating payment links and showing whitelabel payment statuses.
- Use AngularJS to display payment status indicators (e.g., Paid Active, Paid Inactive).

#### 4. Email Notifications
- Create templates for payment confirmations, failures, and subscription updates.

#### 5. Testing and Deployment
- Test in Stripe's sandbox.
- Conduct User Acceptance Testing (UAT).
- Deploy after successful testing.

### Implementation Details

#### 1. Payment Status Indicators
- **UI Example:**
  ```html
  <div class="app-states col-md-6 padding-top-five pull-right w-fit-content">
      <span class="paid-active-state margin-right-ten"></span>
      <p class="margin-bottom-zero margin-right-twenty">Paid Active</p>
      <span class="paid-inactive-state margin-right-ten"></span>
      <p class="margin-bottom-zero margin-right-twenty">Paid Inactive</p>
      <span class="not-paid-active-state margin-right-ten"></span>
      <p class="margin-bottom-zero margin-right-twenty">Not Paid Active</p>
      <span class="not-paid-inactive-state margin-right-ten"></span>
      <p class="margin-bottom-zero">Not Paid Inactive</p>
  </div>
  ```
- **Logic:** Only these four states will be displayed.

#### 2. Payment Link Generation
- **Trigger:** Clicking "Generate Payment Link" opens a dialog.
- **Dialog Inputs:**
  - Email: Prefilled and editable.
  - Plans: Dropdown listing Stripe plans retrieved via API.
- **Action:**
  - Create a Stripe Checkout session.
  - Return the payment link to the admin.

#### 3. Stripe Webhooks
- **Success Event:**
  - Retrieve `whitelabelId` from event metadata.
  - Mark the whitelabel as active and record payment details.
- **Failure/Other Events:**
  - Update subscription status as needed.

#### 4. Pseudo Code

**Generate Payment Link:**
```javascript
function generatePaymentLink(whitelabelId, email, selectedPlan) {
    const config = getStripeConfig(whitelabelId);

    const session = stripe.createCheckoutSession({
        customer_email: email,
        line_items: [{ plan: selectedPlan, quantity: 1 }],
        success_url: "https://yourdomain.com/success?session_id={CHECKOUT_SESSION_ID}",
        cancel_url: "https://yourdomain.com/cancel",
        metadata: { whitelabelId: whitelabelId }
    });

    savePaymentSession(whitelabelId, session.id, selectedPlan);
    return session.url;
}
```

**Handle Webhook Events:**
```javascript
function handleStripeWebhook(event) {
    if (event.type === "checkout.session.completed") {
        const session = event.data.object;
        const whitelabelId = session.metadata.whitelabelId;

        updateWhitelabelStatus(whitelabelId, "active");
        recordPayment(whitelabelId, session);
    }
    // Handle other event types as needed
}
```

### Additional Considerations

- **Error Handling:** Ensure robust error handling for payment failures and webhook errors.
- **Scalability:** Support concurrent payment processes without performance issues.
- **Logging and Monitoring:** Log all payment transactions and set up monitoring for anomalies.
- **Compliance:** Adhere to PCI DSS and GDPR regulations.
