Use API keys to authenticate API requests.
Stripe authenticates your API requests using your account’s API keys. Stripe raises an [invalid request error](https://stripe.com/docs/error-handling#invalid-request-errors) if you don’t include a key, and an [authentication error](https://stripe.com/docs/error-handling#authentication-errors) if the key is incorrect or outdated.

You can use the [Developers Dashboard](https://dashboard.stripe.com/test/apikeys) to reveal, revoke, and create secret API keys. If you’re setting up Stripe through a third-party platform (3PP), reveal your API keys in live mode to begin processing payments.

[API Keys](https://stripe.com/docs/keys)

Our API applies the anatomy of a Flask route in two parts:
The @app.get("/store") endpoint decorator specifies that the route is a GET request, which means that the server is responding to a request for data from a client. 
The function that follows the decorator is responsible for any processing the request requires, such as querying a database, validating input, or generating a response.
 The function then returns a response, usually JSON-encoded data, along with an appropriate HTTP response code. 
The response can also include authentication information and relevant nouns.
 Finally, the response can be in any text format, such as XML, HTML, YAML, or plain text.


The endpoint decorator @app.get("/store") and the function. 
the decorator registers the route's endpoint with Flask. That's the /store bit.
Then, the function runs and returns [JSON-encoded](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/JSON-encoded) responses, specific [HTTP](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/HTTP) response codes, authentication, and nouns.
It can also return anything represented as text (e.g., XML, HTML, YAML, plain text, or almost anything else).