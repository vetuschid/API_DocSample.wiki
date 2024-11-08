This is a sample of mockup API documents.



# Sample Stripe API Documentation
## Introduction
 - What is Stripe?
 - Purpose of this document
 - How to use

## How to Connect to API
 - To connect, use the https://api.stripe.com/ base URL. 
 - For full access, register for an account on stripe.com

## How to Authenticate the Stripe API
 - Within your Stripe account, access you API
 - Open your Secret API Key
 - Types of Authentication
   - Bearer Token

 Ex. of a token:

curl https://api.stripe.com/v1/charges \
  -u sk_test_51QIJCtIyGSMw2zd5A6pSl3TYbAvx4OtWXTi0kZmT4HDzBQeiWymfIO3VQjtcnUYoh0PmBaTNEz1HaM62wzxY15e5006uZrO8Tk:

## Requests and Responses
 - Request you can use
 - Expected Responses

## Functionality
What are some uses of the Stripe API

As a developer using the API, you can utilize the following functions:
- Check an account balance 
- Create charges
- Create a new customer

### Balance

- Use the balance request to display the amount available in user's the checking account. 

Only `GET` operations are available for this request. 

Operation Endpoint:
`{{baseUp}}/v1/balance`

Response:

`{`
  `"object": "balance",`
  `"available": [`
    `{`
      `"amount": 0,`
      `"currency": "usd",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `],`
  `"livemode": false,`
  `"pending": [`
    `{`
      `"amount": 0,`
      `"currency": "usd",`
      `"source_types": {`
        `"card": 0`
      `}`
    `}`
  `]`
`}`


