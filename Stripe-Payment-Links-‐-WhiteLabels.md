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
- Make sure to create corresponding indexes.

#### 2. Backend Changes
- Implement endpoints for generating payment links.
- Update Stripe webhook to update WL payment and activation status.

#### 3. Frontend Updates
- Add a new option for WL management for generating payment links.
- Create a new Dialog to setup the WL payment Link.
- Display payment status indicators (e.g., Paid Active, Paid Inactive).

#### 4. Email Notifications
- Create templates for payment confirmations, failures, and subscription updates.

### Implementation Details

#### 1. Payment Status Indicators
- **UI Example:**
  ```html
      <span ng-if="paid and active" class="paid-active-state margin-right-ten"></span>
      <span ng-if="paid and not active" class="paid-inactive-state margin-right-ten"></span>
      <span ng-if="not paid and active" class="not-paid-active-state margin-right-ten"></span>
      <span ng-if="not paid and not active" class="not-paid-inactive-state margin-right-ten"></span>
  ```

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
  - Mark the whitelabel as active and insert the payment details into the newly created column  `paymentsData`.
- **Failure/Other Events:**
  - Update subscription status as needed.

#### 4. Pseudo Code

**Generate Payment Link:**
```javascript
// in bfStripe create a new method createWLCheckoutSession with metadata support
    async createCheckoutSession(wlId, stripePriceId, email) {
        try {
            return await this.stripe.checkout.sessions.create({
                mode: 'subscription',
                line_items: [
                    {
                        price: stripePriceId,
                        quantity: 1,
                    },
                ],
                customer_email: email,
                client_reference_id: wlId,
                success_url: redirectUrl,
                cancel_url: redirectUrl,
                metadata: { whitelabelId: whitelabelId }
            });
        } catch (error) {
            logger.error('Error creating Stripe checkout session:', error);
            throw error;
        }
    }
```

**Handle Webhook Events:**
```javascript
function handleStripeWebhook(event) {
    // catch WL events
    if (event.type === "checkout.session.completed" && session.metadata && session.metadata.whitelabelId) {
        const session = event.data.object;
        const whitelabelId = session.metadata.whitelabelId;
        // updateWhitelabelStatus(whitelabelId, "active");
    }
    // Handle other event types as needed
    // payment failed
    // ....
}
```

**Alter DB add 2 new columns:**
```sql
DELIMITER $$
DROP PROCEDURE IF EXISTS add_column $$
CREATE PROCEDURE add_column()
BEGIN
IF NOT EXISTS( (SELECT * FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE()
        AND COLUMN_NAME='paymentsData' AND TABLE_NAME='whitelabels') ) THEN
    ALTER TABLE whitelabels ADD `paymentsData` json DEFAULT NULL;
END IF;
END $$
CALL add_column() $$
DELIMITER ;

DELIMITER $$
DROP PROCEDURE IF EXISTS add_column $$
CREATE PROCEDURE add_column()
BEGIN
IF NOT EXISTS( (SELECT * FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE()
        AND COLUMN_NAME='isPaid' AND TABLE_NAME='whitelabels') ) THEN
    ALTER TABLE whitelabels ADD `isPaid` json DEFAULT NULL;
END IF;
END $$
CALL add_column() $$
DELIMITER ;
```

**Add corresponding indexes:**
```sql
DELIMITER $$
ALTER TABLE `whitelabels`
ADD INDEX `idx_paymentsData` (`paymentsData` ASC);

ALTER TABLE `whitelabels`
ADD INDEX idx_stripe_customerId ((CAST(JSON_UNQUOTE(JSON_EXTRACT(paymentsData, "$.stripe.customerId")) AS CHAR(36)))) USING BTREE;
DELIMITER ;
```