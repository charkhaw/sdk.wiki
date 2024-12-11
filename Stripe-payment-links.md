# Stripe Payment Links Integration for App Management

## Overview
This technical specification outlines the implementation of Stripe payment links within our Whitelabel app management section to enhance the payment collection process and improve payment tracking.

## Background
Currently, admins can manually marks apps as paid within the management tool, leading to several challenges:

- No automated connection between payments and app activation
- Limited payment tracking capabilities
- Potential loss of customer payment information
- Manual intervention required for app activation
- No standardized payment collection process

## Goals

- Provide CS team with ability to generate and manage payment links
- Automate app activation based on successful payments
- Maintain complete payment records and customer information
- Leverage existing Stripe pricing table and webhook infrastructure
- Ensure traceable relationship between payments, customers, and apps

## Things to Consider
- Links should be available only for BF WL?
- Links should be available only for WL with stripe payments?
- Should we generate link for inactive apps?

## Technical Implementation
### UI Chnages
- Add an option: "Copy Payment Link" in app list actions
- Add A link inside App Management "Payment Link"
- Link should be present in popup and full page
### Technical Changes
#### New API  
- Create new `api` under /api/whitelabel/app/paymentLink
    - route: /api/whitelabel/app/:appId/paymentLink
    ```javascript
      // fetch Whitelabel stripe config
      // use `stripe.paymentLinks.create` to create a new payment link
      // set the callback URL in options
      // return payment link url in case of success
    ```
#### Controller changes
- call the above api in order to display the payment link in:
  - app list 
  - app management dialog
  - app management page

### Note
- all logic previously implemented in webhook and callback url will remain the same
- no extra actions are required other than generating the payment link, since the webhook will take care of the rest same as for the callback

