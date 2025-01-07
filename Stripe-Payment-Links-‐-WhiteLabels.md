## Stripe Payment Links Integration for Whitelabels in SystemAdmin

### Overview
This technical specification outlines the integration of Stripe payment links within the SystemAdmin's Whitelabel Management tool. The objective is to streamline the payment collection process, enhance payment tracking, and automate whitelabel activations based on payment status.

### Goals
1. **Enable System Admins to Generate and Manage Payment Links:**
   - Provide an interface within Whitelabel Management to generate Stripe payment links.
2. **Automate Whitelabel Activation Based on Payment Status:**
   - Automatically activate whitelabels upon successful payment.
   - Initially, mark newly created whitelabels as inactive until payment confirmation.
3. **Maintain Comprehensive Payment Records and Customer Information:**
   - Track all payment-related activities and customer details within the system.

### High-Level Plan

#### 1. Enhance Database Schema
- Add `paymentData` and `isPaid` columns to the `whitelabels` table to store payment-related information and track payment status.

#### 2. Update Server-Side Code
- Implement endpoints for payment link generation and webhook handling.
- Enhance Stripe helper class to handle payment link creation and processing of webhook events.
- Update DAO to save payment sessions and update payment statuses.

#### 3. Update Client-Side Code
- Add UI elements for generating payment links and displaying whitelabel statuses.
- Integrate Stripe payment link functionality into Whitelabel Management pages.

#### 4. Update User Interface
- Add visual indicators for whitelabel payment statuses (e.g., Paid Active, Paid Inactive, Not Paid Active, Not Paid Inactive) similar to the app states feature.

#### 5. Create and Update Email Templates
- Develop templates for payment confirmations, failures, and subscription updates.

#### 6. Testing and Deployment
- Conduct thorough testing in Stripe's test environment.
- Perform User Acceptance Testing (UAT).
- Deploy updates to production after successful testing.

### Implementation Details

#### 1. Payment Status Indicators
- **UI Implementation:**
  - Use AngularJS to display status marks near the whitelabel name.
  - Markup example:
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
- **Status Logic:** No trial states for whitelabels. Only Paid Active, Paid Inactive, Not Paid Active, and Not Paid Inactive will be displayed.

#### 2. Payment Link Generation Dialog
- **Trigger:** Clicking "Generate Payment Link" opens a dialog.
- **Dialog Specifications:**
  - **Title:** "Payment Link - {Whitelabel Name}"
  - **Inputs:**
    - **Whitelabel Email:**
      - Prefilled with the whitelabel's email.
      - Editable to allow admins to modify if necessary.
    - **Plans:**
      - Dropdown selection listing all configured Stripe plans.
      - Fetch pricing tables, publishable keys, and secret keys from the whitelabel (e.g., `whitelabelId = 1717`).
      - Display plans similarly to the endpoint `/api/stripe/:whitelabelId/plans`.

#### 3. Stripe Checkout Session Creation
- **Action:** Upon clicking "Generate Payment Link":
  - Create a new Stripe Checkout session.
  - Pass the whitelabel ID to associate the payment with the correct entity.
  - Generate and display the payment link to the admin.

#### 4. Webhook Enhancements for Payment Confirmation
- **Payment Success:**
  - Detect payment type "whitelabel".
  - Retrieve whitelabel ID from the event data.
  - Update the whitelabel status to active in the system.
- **Payment Failures & Subscription Status:**
  - Monitor events to update subscription statuses accordingly.
- **Separation of Concerns:**
  - Ensure whitelabel payment events are processed independently from app-related events to avoid data mixing.

#### 5. Pseudo Code

##### Generating a Payment Link
```javascript
function generatePaymentLink(whitelabelId, email, selectedPlan) {
    // Fetch Stripe configuration for the whitelabel
    config = getStripeConfig(whitelabelId);

    // Create Stripe Checkout session
    session = stripe.createCheckoutSession({
        customer_email: email,
        line_items: [{ plan: selectedPlan, quantity: 1 }],
        success_url: "https://yourdomain.com/success?session_id={CHECKOUT_SESSION_ID}",
        cancel_url: "https://yourdomain.com/cancel",
        metadata: { whitelabelId: whitelabelId }
    });

    // Save session details to the database
    savePaymentSession(whitelabelId, session.id, selectedPlan);

    return session.url;
}
```

##### Handling Webhook Events
```javascript
function handleStripeWebhook(event) {
    if (event.type == "checkout.session.completed") {
        const session = event.data.object;
        const whitelabelId = session.metadata.whitelabelId;

        // Update whitelabel status to active
        updateWhitelabelStatus(whitelabelId, "active");

        // Record payment details
        recordPayment(whitelabelId, session);
    }

    // Handle other relevant event types...
}
```

### Additional Considerations

- **Error Handling:**
  - Implement robust error handling for payment failures, network issues, and webhook processing errors.
- **Scalability:**
  - Ensure the system can handle a large number of concurrent payment link generations and webhook events without performance degradation.
- **Logging and Monitoring:**
  - Implement comprehensive logging for payment transactions and webhook events.
  - Set up monitoring to alert the team of any anomalies or failures in the payment processes.
- **Compliance:**
  - Ensure adherence to PCI DSS and GDPR regulations.
