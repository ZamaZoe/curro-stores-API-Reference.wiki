Use API keys to authenticate API requests.
Stripe authenticates your API requests using your account’s API keys. Stripe raises an [invalid request error](https://stripe.com/docs/error-handling#invalid-request-errors) if you don’t include a key, and an [authentication error](https://stripe.com/docs/error-handling#authentication-errors) if the key is incorrect or outdated.

You can use the [Developers Dashboard](https://dashboard.stripe.com/test/apikeys) to reveal, revoke, and create secret API keys. If you’re setting up Stripe through a third-party platform (3PP), reveal your API keys in live mode to begin processing payments.

[API Keys](https://stripe.com/docs/keys)