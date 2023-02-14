# Introduction
Kurro  API is a store resource archetype organized around REST with Flask and Python; it has consistent, intuitive, and predictable resource-oriented URLs, allowing clients to perform the following operations: 
* Create and retrieve information about stores.
* Create, retrieve, search for, update, and delete items in those stores.
* Create tags, link them to items, and search for them with specific tags.
* Add user authentication to the client apps using the API. 

Our API applies the anatomy of a Flask route in two parts: 
* the endpoint decorator `@app.get("/store")` registers the route's endpoint with Flask. That's the `/store` bit. 
* Then, the function runs and returns [JSON-encoded](JSON-encoded) responses, specific [HTTP](HTTP) response codes, authentication, and nouns. 
*  It can also return anything represented as text (e.g., XML, HTML, YAML, plain text, or almost anything else).

You can utilize this API in development mode to test all the endpoints; the API key obtained to authenticate the requests determines whether the request is in development or production mode. 

The Kurro API doesn't support bulk updates. You can work on only one object per request.

The Kurro API differs for every account as we release new [versions](https://kurro.com/docs/api#versioning) and tailor functionality. You can log in to see docs customized to your API version with your test key and data.

> #### Here is the link to access our [BASE URL](https://ladivinefreelancewriters.wordpress.com/2022/11/14/rest-api-with-python-and-flask/) 

# Authentication
Kurro API uses [JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs) to authenticate requests. The Flask app signs the JWTs through its signature using the secret key (the username and password), then the API validates the login information, generates the JWT, and sends the [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) to the client. The API decodes the generated access token and determines which mode this app will use, see an example below: 

![An example of a secret key](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/jwts1.png)
 
### Client-side ([requestBody&response](https://ladivinefreelancewriters.wordpress.com/2022/11/15/api-overview-2/)):
![generated access token](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/authentication3.jpeg) 

In the JWT, our API stores the user ID; the client then keeps the JWT([access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token)) and sends it to the API on every request. The API treats requests that include a JWT as "logged in."

To avoid re-authentication when the JWT expires, our API provides users with two tokens at login: an [access token]( [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) ) that they can use to access the endpoints and a [refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token) that they can use to gain a new access token without having to provide their username and password all over again, see an example below:

![access and refresh token](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/authentication5.jpeg)

The important thing here is token freshness.
 * A **fresh access token** is given to users immediately after logging in.
 * A **non-fresh access token** is given to users when they use their refresh token.

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail

There's a lot more information about JWTs here: https://jwt.io/introduction. This includes information such as:

What is stored inside a JWT?
Are JWTs secure?

# Do not forget to include the example of the access token refresh and secret key

This API uses [JWT's](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTS) to authenticate users. 

[API Keys](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/Kurro-Docs/_edit)
> ![JWT vs. ACCESS TOKEN?](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/access%20token.jpeg)
# Connected Accounts

# Errors

# Expanding Responses

# Idempontent Requests

# Metadata

# Pagination

# Versioning


