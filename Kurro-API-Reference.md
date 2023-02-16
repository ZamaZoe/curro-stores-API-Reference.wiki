# Introduction
Kurro API is a store resource archetype organized around** REST** with Flask-Smorest and Python; it has consistent, intuitive, and predictable resource-oriented URLs, which makes interacting with them more natural; accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies,  allowing clients to perform the following operations: 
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
### User Authentication with Flask-JWT-Extended

Kurro API uses [JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs) to authenticate requests. The Flask app signs the JWTs through its signature using the secret key (the username and password), then the API validates the login information, generates the JWT, and sends the [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) to the client. The API decodes the generated access token and determines which mode this app will use.

In the JWT, our API stores the user ID; the client then keeps the JWT([access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token)) and sends it to the API on every request. The API treats requests that include a JWT as "logged in." **See the example below:** 

`    app.config["JWT_SECRET_KEY"] = "zamazoe"`, `str(secrets.SystemRandom().getrandbits(128))`
`    jwt = JWTManager(app)`
 
##### Client-side ([requestBody&response](https://ladivinefreelancewriters.wordpress.com/2022/11/15/api-overview-2/)):

`{
 "username": "zamazoe6",
 "password": "1234"
}
`


response: `status: 200 OK`

`{`
    `"access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6dHJ1ZSwiaWF0IjoxNjc2MzcyMDUyLCJqdGkiOiJhODBjNTRiMy0yNDdhLTRhNmQtYjY1ZS1iYTAwNjUwOTJjMzIiLCJ0eXBlIjoiYWNjZXNzIiwic3ViIjoxNSwibmJmIjoxNjc2MzcyMDUyLCJleHAiOjE2NzYzNzI5NTIsImlzX2FkbWluIjpmYWxzZX0.MgZH138v7wIE87ecghvKr033btqBMvWCiGhfPxSazWU",}`


### Token Refreshing

To avoid re-authentication when the JWT expires, our API provides users with two tokens at login: an [access token]( [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) ) that they can use to access the endpoints and a [refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token) that they can use to gain a new access token without having to provide their username and password all over again, see an example below:

![access and refresh token](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/authentication3.jpeg)

### For a client, the authentication is a three-step process:
1. Send the access token they've stored (whether fresh or not).
2. If API responds with a 401 unauthorized, use the refresh token to get a new access token and try again to get a non-fresh token.
3. If the API responds with another 401 unauthorized, ask the user to log in again to get a fresh access token. 

### Further Possible reasons for 401 unauthorized response: 

![401 Unauthorized](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/401-%20unauthorized%20finally%20final.png)


### Note: The token freshness plays an important role:

 *   A  **fresh access token** is given to users immediately after logging in.
 * A **non-fresh access token** is provided to users when they continue to use their refresh token.

### Conclusion

Users must process all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

There's a lot more information about JWTs here: https://jwt.io/introduction. That includes information such as:

What is the content inside a JWT?
Are JWTs secure?

# Connected Accounts

# Errors
### Please revise this !!!
Kurro uses standard HTTP response status codes to indicate the success or failure of an API request; to improve the functioning of the API, Kurro also utilizes the abort function from Flask-Smorest to abort a request with an HTTP error code. That helps write tailored messages by including a bit of extra information. 

### Examples: 
`@app.get("/store/<string:store_id>")`
`def get_store(store_id):`
    `try:`
        `return stores[store_id]`
    `except KeyError:`
        `abort(404, message="Store not found.")`


`@app.get("/item/<string:item_id>")`
`def get_item(item_id):`
    `try:`
        `return items[item_id]`
    `except KeyError:`
        `abort(404, message="Item not found.")`

Codes in the 2xx range indicate success, while Codes in the 4xx indicate an error that failed given the information provided (e.g., a required parameter was omitted, a charge failed, etc.). Codes in the 5xx range indicate an error with Kurro's servers (these are rare).
Some 4xx errors that could be handled programmatically (e.g., a card is [declined](https://stripe.com/docs/declines)) include an [error code](https://stripe.com/docs/error-codes) that briefly explains the error reported.

![HTTP status code summary](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/Presentation%2012.png)


# Expanding Responses



# Idempontent Requests
Updating models with SQLAlchemy
A frequent operation in REST APIs is the "upsert", or "update or insert".

This is an idempotent operation where we send the data we want the API to store. If the data identifier already exists, an update is done. If it doesn't, it is created.

This idempotency is frequently seen with PUT requests. You can see it in action here:
# Metadata

# Pagination

# Versioning


