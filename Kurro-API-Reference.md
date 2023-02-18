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

To avoid re-authentication when the JWT expires, our API provides users with two tokens at login: an [access token]( [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) ) they can use to access the endpoints and a [refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token) to gain a new access token without having to provide their username and password all over again, see an example below:

![access and refresh token.3](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/postman.3.png)

 * A **fresh access token** is given to users immediately after logging in.
 * A **non-fresh access token** is provided to users when they continue to use their refresh token.

### Conclusion

Users must process all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

# Connected Accounts

# API Errors
Kurro uses standard HTTP response status codes to indicate the success or failure of an API request along with the abort function from Flask-Smorest, which helps with writing tailored messages. See the example below: 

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

Status codes in the 2xx range indicate success or successfully created. In contrast, the 4xx indicates an error that failed because the user did not provide appropriate information for that specific request (e.g., message="A store with that name already exists.", message="Admin privilege required." etcetera.). Status codes in the 5xx range indicate an error with Kurro's servers (e.g., message="An error occurred while inserting the item) - this kind of error barely occurs. 

## Kurro API HTTP  status Codes 


![HTTPS Status Code Summary](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/HTTPS%20Status%20Code.png)


## Error Types


![401 Unauthorized](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/401-%20unauthorized%20finally%20final.png)

### Attributes
Below is the list of possible error attributes that the Kurro API can return: 

![Error Attributes](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/attributes..png)

## Handling Errors
Our client libraries can produce various errors when creating stores and items in stores, such as authentication errors, incorrect data types, and invalid parameters.   

Related guide: [Error Handling](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/Handling-Errors)

# Expanding Responses
* Flask-Smorest uses flask_smorest.abort to return error responses instead of manually returning the error JSON and error code.
* Flask-Smorest projects define marshmallow schemas that represent incoming data (for deserialization and validation) and outgoing data (for serialization). It uses these schemas to automatically validate the data and turn Python objects into JSON.
* A small improvement we can do on this is use the abort function from Flask-Smorest, which helps us write these messages and include a bit of extra information too.
* At the moment when we create items and stores, we expect there to be certain items in the JSON body of the request. If those items are missing, the app will return an error 500, which means "Internal Server Error". Instead of that, it's good practice to return an error 400 and a message telling the client what went wrong. To do so, let's inspect the body of the request and see if it contains the data we need. Let's change our create_item() function to this:

### Intergrity Error
### SQLachemyError

* Note here we're catching two different errors, IntegrityError for when a client attempts to create a store with a name that already exists, and SQLAlchemyError for anything else.
* Since the StoreModel's name column is marked as unique=True, then an IntegrityError is raised when we try to insert another row with the same name.
### Get models by ID from the database using SQLAlchemy
Using the model class's query attribute, we have access to two very handy methods:

ItemModel.query.get(item_id) gives us an ItemModel object from the database where the item_id matches the primary key.
ItemModel.query.get_or_404(item_id) does the same, but makes Flask immediately return a "Not Found" message, together with a 404 error code, if no model can be found with that ID in the database.

When we use `.get_or_404()` and nothing is found, this is the response from the API:

`{"code": 404, "status": "Not Found"}`

The status code of this response is also 404.

* We're going to use .get_or_404() repeatedly in our resources!
### Delete models with relationships using cascades

When you delete a model that has a relationship to other models that still exist, the default behavior in SQLAlchemy with PostgreSQL is to raise an error. This is because SQLAlchemy does not want to allow you to accidentally delete data that is still being used by other models.

Let's say you have a Store 1 that has two items, Item 1 and Item 2. If you try to delete Store 1 without first deleting Item 1 and Item 2, SQLAlchemy will raise an error because the items are still related to the store.

This means the items have a Foreign Key that references the store you're trying to delete. If the store actually was deleted, the items have a store ID that references something that doesn't exist.

To fix this, you can use a feature called "cascading deletes". Cascading deletes allow you to specify that when a model is deleted, any related models should also be deleted automatically.

SQLAlchemy makes it easy to add cascades to our models, here's how you might do that!

Let's say you have a Store 1 that has two items, Item 1 and Item 2. If you try to delete Store 1 without first deleting Item 1 and Item 2, SQLAlchemy will raise an error because the items are still related to the store.

This means the items have a Foreign Key that references the store you're trying to delete. If the store actually was deleted, the items have a store ID that references something that doesn't exist.

To fix this, you can use a feature called "cascading deletes". Cascading deletes allow you to specify that when a model is deleted, any related models should also be deleted automatically.

SQLAlchemy makes it easy to add cascades to our models, here's how you might do that!
# Idempontent Requests
Updating models with SQLAlchemy
A frequent operation in REST APIs is the "upsert", or "update or insert".

This is an idempotent operation where we send the data we want the API to store. If the data identifier already exists, an update is done. If it doesn't, it is created.

This idempotency is frequently seen with PUT requests. You can see it in action here:
# Metadata

# Pagination

# Versioning


