### Install the module

*Assumptions: You have a working instance of Orchard (version 1.9.0 or above) and have already installed and configured the OShop module which this module: OShop.PayPal depends on.*

At the time of writing this wiki, there is no officially released version of the OShop.PayPal module. If when reading this wiki there is an official version released, you may choose to download and install that instead. The instructions below cover installing the latest development version available.

### Download the module ZIP file

Navigate to the  home page of the github project fork, such as this one or the parent github project [OShop/OShop.PayPal](https://github.com/OShop/OShop.PayPal). Under normal circumstances, you would choose to install the module downloaded from the parent github project [OShop/OShop.PayPal](https://github.com/OShop/OShop.PayPal), unless there was a specific feature you want which is only available in a forked project.

**(1)** Click the 'Download ZIP' button and save it to a location on your computer where you can easily find it.

https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Github-OShop-PayPal-project-home-download-ZIP-button.gif

**(2)** Extract the contents of the ZIP file. 

**(3)** Rename the extracted folder to 'OShop.PayPal'.

https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/OShop-PayPal-folder-structure.gif

**(4)** Copy this folder and its contents into the 'Modules' folder in the root directory of your Orchard instance.

https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Orchard-root-module-folder.gif

### Enable the OShop.PayPal feature

**(5)** Navigate to: Orchard Dashboard > Modules > Features

**(6)** Locate the OShop.PayPal feature and click 'enable'.

https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Orchard-dashboard-modules-enable-OShop-PayPal-feature.gif

**(7)** If everything went well you will see the message "OShop PayPal was enabled" in green appear and if it was not already enabled you will also see "OShop Payment was enabled" as the OShop PayPal depends on it.

https://raw.githubusercontent.com/wiki/lfurzewaddock/OShop.PayPal/image/Orchard-dashboard-modules-enable-OShop-PayPal-feature-complete.gif

**(8)** You have successfully installed the OShop PayPal module for OShop in your Orchard CMS instance. 

Visit the Orchard documentation: [Enabling and disabling features](http://docs.orchardproject.net/Documentation/Enabling-and-disabling-features)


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
