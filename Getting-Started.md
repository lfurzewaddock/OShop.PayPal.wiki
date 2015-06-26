### Install the module

Assumptions: You have a working instance of Orchard (version 1.9.0) or above and have already installed and configured the OShop module which OShop.PayPal module depends on.


[https://developer.paypal.com](https://developer.paypal.com)

[https://developer.paypal.com/webapps/developer/docs/integration/direct/make-your-first-call/](https://developer.paypal.com/webapps/developer/docs/integration/direct/make-your-first-call/)

Login

Dashboard

My apps

Click 'Create App' button.

Enter an 'App name' and select a 'Sandbox developer account' / email address

Click 'Create App' button.

You will need to copy the Client ID and secret strings under the heading 'Credential Pairs' into the relevant fields within OShop > Settings > PayPal (tab).

### Supported 3 letter currency code required

Ensure you have entered a supported 3 letter currency code in the 'Iso Code' field, e.g. EUR or GBP

*OShop > Settings > General - Iso Code*

Visit the PayPal developer documentation: [Country & Currency Support for PayPal REST API Payments](https://developer.paypal.com/docs/integration/direct/rest_api_payment_country_currency_support/)


