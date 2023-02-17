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

![access and refresh token](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/Access_token_refresh.v1.png)

 * A **fresh access token** is given to users immediately after logging in.
 * A **non-fresh access token** is provided to users when they continue to use their refresh token.

### Conclusion

Users must process all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

# Connected Accounts

# Errors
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

## Handling Errors
* It provides Swagger (with Swagger UI) and other documentations out of the box. It uses the same marshmallow schemas you use for API validation and some simple decorators in your code to generate the documentation.
* Flask-Smorest uses flask_smorest.abort to return error responses instead of manually returning the error JSON and error code.
* Flask-Smorest projects define marshmallow schemas that represent incoming data (for deserialization and validation) and outgoing data (for serialization). It uses these schemas to automatically validate the data and turn Python objects into JSON.


### Adding error handling on creating items and stores
* when we create items and stores, we expect there to be certain items in the JSON body of the request.If those items are missing, the app will return an error 500, which means "Internal Server Error".Instead of that, it's good practice to return an error 400 and a message telling the client what went wrong.
- Here not only we need to validate data exists,
- But also what type of data. Price should be a float, see the example shown in the screenshot below:

![Error Handling](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/handling%20errors.png)
  
 ### The PROPAGATE_EXCEPTIONS
value is used so that when an exception is raised in an extension, it is bubbled up to the main Flask app so you'd see it more easily.

### Adding marshmallow schemas
The marshmallow[1](https://rest-apis-flask.teclado.com/docs/flask_smorest/marshmallow_schemas/#fn-1) library is used to define what data fields we want, and then we can pass incoming data through the validator. We can also go the other way round, and give it a Python object which marshmallow then turns into a dictionary. See the screenshot below:

![marshmallow schemas](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/marshamallow%20schemas.png)

The id field is a string, but it has the dump_only=True argument. This means that when we use marshmallow to validate incoming data, the id field won't be used or expected. However, when we use marshmallow to serialize data to be returned to a client, the id field will be included in the output.

The other fields will be used for both validation and serialization, and since they have the required=True argument, that means that when we do validation if the fields are not present, an error will be raised.

marshmallow will also check the data type with fields.Float and fields.Int.

****As you can see, these are not required=True. I've also taken off the id and store_id fields, because:****

****This schema will only be used for incoming data, and we will never receive an id.****
****We don't want clients to be able to change the store_id of an item. If you wanted to allow this, you can add the store_id field here as well.****

`class ItemUpdateSchema(Schema):`
    `name = fields.Str()`
    `price = fields.Float()`

also for store schema
`class StoreSchema(Schema):`
    `id = fields.Str(dump_only=True)`
    `name = fields.Str(required=True)`

## Validation with marshmallow
Now that we've got our schemas written, let's use them to validate incoming data to our API.
When we use marshmallow for validation with Flask-Smorest, it will inject the validated data into our method for us.

![adding Validation ](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/adding%20validation%20marshmallow.png)
## Error handling with Flask-JWT-Extended

There are many things that could go wrong with JWTs:

The JWT may be expired (they don't last forever!)
The JWT may be invalid, such as if the client makes changes to it
A JWT may be required, but none was provided
There's more (we'll look at them in coming lectures!)

JWT Claims and Authorization
JWT claims are extra data we can add to the JWT. For example, we could store in the JWT whether the user whose ID is stored in the JWT is an "administrator" or not.

By doing this, we only have to check the user's permissions once, when we create the JWT, and not every time the user makes a request.

To add a custom claim to a JWT we define a function similar to the error handling functions we wrote in the last lecture:

## Error handling when a fresh token is required
When a fresh token is required but a non-fresh token is provided, we want the Flask app to return a message to that effect. We can do this just as we did with the other Flask-JWT-Extended configurations:

## Error handling duplicate emails
In our UserRegister resource we are checking for duplicate usernames, but we should also check for duplicate emails. Otherwise, if a user tries to sign up with an email that already exists in the database, they'll get an ugly error.

So voilà, we're now sending an email when a user signs up!

But sending an email can take a non-trivial amount of time... Wouldn't it be nice if we could offload the task of sending emails to another process, so that it happens in the background without our API user having to wait?

[Edit this page](https://github.com/tecladocode/rest-apis-flask-python/tree/develop/docs/docs/12_task_queues_emails/02_send_email_user_registration/README.md)

# Expanding Responses



# Idempontent Requests
Updating models with SQLAlchemy
A frequent operation in REST APIs is the "upsert", or "update or insert".

This is an idempotent operation where we send the data we want the API to store. If the data identifier already exists, an update is done. If it doesn't, it is created.

This idempotency is frequently seen with PUT requests. You can see it in action here:
# Metadata

# Pagination

# Versioning


