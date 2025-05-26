This is the technical writing portfolio.

# Sample API Documentation
## Introduction

-> What is stripe; What`s this API all about; Use this API for.....financial management of online stores.....

## How to connect to the Stripe API
.... To connect to the Stripe API, you need to use the https://stripe.com base URL.

You also need to register for an account on Stripe.com to be able to get full access....

## How to Authenticate the Stripe API
Go there....do that....obtain the API Key.
Stripe API supports the following types of authentication:
- bearer token.....
Give an example of how it may look like:
Authorization Bearer sk_test_51RT5j2R5LRXYNJiwtqfMp91KUseNWzRo0PqvX687sUbjy77A0U8tEpr4u3mqLH8QlfwUiP1gX1KUcdU2oOoMAb7U00jCcNdhFB

## Requests and Responses of the Stripe API

What are the requests you can use.....
What can you request as a response....
200 OK....
400 Bad Request...

## Functionality 

What you can do with this particular API?

As a Developer using the Stripe API, you can:
- Check balances on a credit card.
-...

### Balance 
You can use the balance request to find out the amount of money you have available on a credit card.

`GET` operation is only possible for this request.
end-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses:

Responses will return standard codes.

Response Code `200:OK`

{
  "object": "balance",
  "available": [
    {
      "amount": 666670,
      "currency": "usd",
      "source_types": {
        "card": 666670
      }
    }
  ],
  "connect_reserved": [
    {
      "amount": 0,
      "currency": "usd"
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 61414,
      "currency": "usd",
      "source_types": {
        "card": 61414
      }
    }
  ]
}

#### Parameters:

`Parameter 1` - This is when you should use it; type; optional/mandatory; do we have prefixed values; enter examples....
