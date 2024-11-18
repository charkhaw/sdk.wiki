#### Objective
Enhance the current system by integrating **Stripe** as an additional payment gateway alongside **Recurly**. Enable seamless switching between Stripe and Recurly via the **WhiteLabel Admin** interface, maintaining backward compatibility and a unified user experience. Ensure all settings are dynamically retrieved based on the WL selected payment gateway.


---

### System Components

1. **WhiteLabel Admin Changes**
   - **API Keys Section**:
     - Extend current functionality to store Stripe-specific settings:
       - **Private Key** (encrypted in DB)
       - **Public Key**
       - **Currency**.
     - Store these in a JSON field in the DB or create a dedicated table for flexibility if queries are anticipated.

   - **Pricing Plan Settings**:
     - Add a payment gateway option: `Recurly`, `Stripe`, or `None`.
     - Ensure UI dynamically updates to show settings for the selected gateway.
     - Include a **Stripe Webhook** configuration section:
       - Mirror the existing functionality for Recurly.
       - Save the webhook URL and other metadata.

2. **App-Level Changes**
   - **Payment Data JSON Updates**:
     - Add fields for Stripe:
       - `stripe_customer_id`
       - `stripe_subscription_id`
   - **Update Payment Information**:
     - Display fields dynamically based on the current gateway.
     - Ensure switching updates all necessary links and verifies gateway settings.
     - Edit “Update Payment Information”: you should show the fields of currently selected (not saved) payment gateway. However the links should target the active payment gateway

3. **Transaction Logs**
   - Enhance the logs to include:
     - Gateway type (`Stripe` or `Recurly`).
     - Detailed steps for critical operations (e.g., subscription creation, errors).

4. **Payment Gateway Switch**
   - **Switch Logic**:
     - Transition from Recurly to Stripe:
       - Unsubscribe from Recurly.
       - Subscribe to Stripe and confirm success.
     - Transition from Stripe to Recurly:
       - Unsubscribe from Stripe.
       - Subscribe to Recurly.
     - Add comprehensive logs for each operation.

---

### Stripe Integration Details

1. **Upgrade and Checkout**
   - Move Current upgrade and checkout logic from selfProv to app.buildfire.com
   - Create a new **Upgrade Page**: (WHY)??
     - Independent from Recurly’s existing implementation. (WHY)??
     - Maintain same design and functionality.
     - Ensure proper context detection for the gateway (Stripe or Recurly).

2. **Payment Management**
   - Operations to implement:
     - **Get Product List** (Stripe plans).
     - **Change Credit Card Information**.
     - **Make Payment**.
     - **Subscribe** and **Change Subscription**.

3. **Webhook Handling**
   - Implement actions similar to Recurly:
     - **Payment Updates** (force login).
     - **Payment Failure Notifications**.
     - **Unsubscribe Events**.

4. **Payment Health Check** (Optional)
   - Daily automated service to:
     - Validate plan IDs and Stripe API status.
     - Notify admin in case of failure.

---

### Compatibility and Backward Support

- Ensure **Recurly** functionality remains unchanged.
- The system must support bi-directional switching between gateways without data loss or errors.

---

### Security Measures

- Encrypt sensitive information like private keys using industry standards.
- Use Stripe’s recommended practices for API key management.
- Store secret information in **Secrets Manager** for System Admin.

---
