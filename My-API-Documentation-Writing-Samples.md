This is the technical writing portfolio of Rita Helli.

# Samples Stripe API Documentation
## Introduction
 -> What is Stripe; What's this API all about; Use this API for ... finance management of online stores...
## How to connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to authenticate to the Stripe API
go there... do that... obtain the API key.
Stripe API supports the following types of authentication:
- bearer token ...
give an example how it may look like:
"Authorization: Use your API key by assigning it to Stripe.apiKey. The Java library will then automatically send this key in each request."

## Request and responses of the Stripe API
What are the requests you can use...
What can you expect as a response...

## Functionality
What can one do using the Stripe API?

As a developer, using the Stripe API you can:
- Check the balance on a credit card
- ...

### Balance
You can use the balance request to find out what amount is available on the credit card.

`GET` operation is possible only for this request!
End-point for this operation

`{{baseUrl}}/v1/balance`

### Response
Responses will return standard codes.

Response code: `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "huf",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "huf",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`


#### Parameters:

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...
