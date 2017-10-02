Welcome to PayIOTA's API documentation!

1. Introduction

The API provides you programmatical access to our payment gateway’s services. It allows you to create new invoices (address/price pairs) from your IOTA seed, and update the IOTA price of an already created invoice. They are implemented as HTTP(s) POST calls to https://payiota.me/api.php 

2. API Setup

All necessary information, such as your API key and verification string can be found on your interface after you sign-up for our service. You need a valid email address to do so. You are responsible for keeping your API key safe.

3. API Response

Our API will return to you a JSON array if the call is an invoice creation. If it is a price compensation call, it will return the new price in integer format (number of IOTA’s). 

4. Invoice creation

To create an address/price pair, you will need to send a POST request to the API URL with the following parameters:

api_key=[your_api_key]&price=[price_in_usd]&custom=[custom_string]&action=new

If the request was successful, you will get a response such as this: 

["YMG9BPGYKCVAHTOLSIOSFNLNHRVBHMVBWEQCCUNOXATFZMBURWSXCSRVMQOWWGUHRELMCKGRWDUXRHBQQSJBMECXUH","29176011"] 

It is a JSON-encoded array. In the 0th place, you have the address your user needs to send the IOTA payment to, for the amount in the 1th place. 

If it was not successful, you will get a raw error coded response such as:

ERR_FATAL_3RD_PARTY

5. Security/Privacy


6. Speed

7. Refunds

8. Fees 

9. IPN 

10. Price Compensation

11. Examples

12. Support
