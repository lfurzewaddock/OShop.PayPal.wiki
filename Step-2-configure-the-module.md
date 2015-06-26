### Create a PayPal app

The OShop.PayPal module implements the PayPal REST API for accepting a PayPal payment. PayPal provides a Sandbox environment for testing before 'going live', switching to the live environment when you are satisfied everything is working as expected.

To use this API in both the Sandbox and live environments, you need to get your application credentials, including an OAuth token used in each API call.

**(1)** Visit the PayPal Developer site [https://developer.paypal.com](https://developer.paypal.com) to create an app.

**(2)** Log in with your existing standard PayPal account or sign up for a new account.

**(3)** Navigate to the PayPal Developer Dashboard.

**(4)** Click 'My apps' under the heading Dashboard on the left side of the page.

**(5)** Click the 'Create App' button.

**(6)** Enter a descriptive 'App name' and select a 'Sandbox developer account' / email address.

**(7)** Click the 'Create App' button.

**(8)** After a short while you will be presented with the details of your new app.

**(9)** Notice the 'Sandbox' / 'Live toggle switch towards the top right corner of the the page. Ensure that 'Sandbox' is selected.

**(10)** Towards the bottom of the page under the heading 'SANDBOX APP SETTINGS' ensure that only the 'Accept payments' option is selected. Remember to click the 'Advanced options' link after 'Accept payments' and check that both 'Future Payments' and 'Billing agreements' option are not selected. 

**(11)** Click the 'Save' button and acknowledge the warning regarding removing features from your app.

**(12)** You will need the 'Client ID' and 'Secret' strings under the heading 'Credential Pairs' to configure your OShop.PayPal module.

### Enter your PayPal app details

**(13)** Navigate to the OShop.PayPal settings

**OShop > Settings > PayPal**

**(14)** Enter your Client ID and Secret strings created earlier and check the 'Use sandbox' check box, before clicking the 'Save' button.

![Orchard dashboard OShop.PayPal enter settings](https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Orchard-dashboard-OShop-PayPal-settings-complete.gif)

**(15)** Click the 'Validate credentials button.

![Orchard dashboard OShop.PayPal validate credentials](https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Orchard-dashboard-OShop-PayPal-settings-validate-credentials.gif)

### Check supported 3 letter currency code

Ensure you have entered a supported 3 letter currency code in the 'Iso Code' field, e.g. EUR or GBP

**OShop > Settings > General - Iso Code**

Visit the PayPal developer documentation: [Country & Currency Support for PayPal REST API Payments](https://developer.paypal.com/docs/integration/direct/rest_api_payment_country_currency_support/) for more information.

### REST API implementation type: Accept a PayPal payment

Visit the PayPal developer documentation: [Accept a PayPal payment](https://developer.paypal.com/docs/integration/web/accept-paypal-payment/#get-payment-approval) for more information.

and

Visit the PayPal developer documentation: [Explore further payment capabilities](https://developer.paypal.com/docs/integration/direct/explore-payment-capabilities) for more information.

### Test in the sandbox before going live

Visit the PayPal developer documentation: [Test REST API transactions](https://developer.paypal.com/docs/integration/direct/test-the-api/) for more information.