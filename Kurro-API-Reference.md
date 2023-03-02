# Introduction
Kurro API is a store resource archetype organized around [REST](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/API---Overview) with Flask-Smorest and Python; it has consistent, intuitive, and predictable resource-oriented URLs, which makes interacting with them more natural; accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies; allows clients to perform all significant CRUD operations. 

Our API applies the anatomy of a Flask route in two parts: 
* the endpoint decorator `@app.get("/store")` registers the route's endpoint with Flask. That's the `/store` bit. 
* Then, the function runs and returns [JSON-encoded](JSON-encoded) responses, specific [HTTP](HTTP) response codes, authentication, and nouns. 
*  It can also return anything represented as text (e.g., XML, HTML, YAML, plain text, or almost anything else).

You can utilize this API in development mode to test all the endpoints; the API key obtained to authenticate the requests determines whether the request is in development or production mode. 

The Kurro API doesn't support bulk updates. You can work on only one object per request.

The Kurro API differs for every account as we release new [versions](https://kurro.com/docs/api#versioning) and tailor functionality. You can log in to see docs customized to your API version with your test key and data.

> ## How to access the Kurro BASE URL 

Here is the link to access our [BASE URL](https://ladivinefreelancewriters.wordpress.com/2022/11/14/rest-api-with-python-and-flask/) 

# Authentication
### User Authentication with Flask-JWT-Extended
Kurro API uses [JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs) to authenticate requests. The Flask app signs the JWTs through its signature using the secret key (the username and password), then the API validates the login information, generates the JWT, and sends the [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) to the client. The API decodes the generated access token and determines which mode this app will use.

In the JWT, our API stores the user ID; the client then keeps the JWT([access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token)) and sends it to the API on every request. The API treats requests that include a JWT as "logged in." See related guide: [JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs)
 
![secret key](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/Secret%20Key%201.png)

### Token Refreshing

To avoid re-authentication when the JWT expires, our API provides users with two tokens at login: an [access token]( [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) ) they can use to access the endpoints and a [refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token) to gain a new access token without having to provide their username and password all over again, see related guide: [access and refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token) 

 * A **fresh access token** is given to users immediately after logging in.
 * A **non-fresh access token** is provided to users when they continue to use their refresh token.

### Conclusion

Users must process all API requests over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

The upcoming version of this API will use an API key for authentication and authorization. 

# How to Interact with Kurro Stores REST API

How to Interact with Kurro Stores REST API

1. Create an account with Kurro Stores.

2. Log in to your account and navigate to the API documentation page.

3. Read the documentation to understand the different endpoints and parameters available.

4. Use a REST client such as Postman to make

Kurro provides an API for all significant CRUD operations related to Stores, letting clients interact with stores, items, tags, and users. As a developer, you can do the following operations: 

* Create stores, each with a name and a list of stocked items.
* Create an item within a store, each with a name and a price.
* Retrieve a list of all stores and their items.
* Given its name, retrieve an individual store and all its items.
* Given a store name, retrieve only a list of an item within it.

Some of the endpoints will require authentication, depending on the status of your account. Paying clients can access specifically allocated endpoints, while free users may not. The endpoint that requires authentication has a lock icon next to the method of a particular operation. Below is the brief meaning of the locks: 

* One 🔒 means the user will need to have authenticated within the last few days to make a request.
* Two 🔒🔒 means the user will need to have authenticated within the last few minutes to make a request.
* No locks mean anybody can make a request.

## Kurro Stores REST API - Core Resources

The core resources of the Kurro Stores REST API are the stores, items (products created in stores), tags, and (users). These resources provide the foundation for the API and allow users to access and manipulate data related to stores, products, and customers.

The following tables list supported REST resources in the API and briefly describe each. In each case, the URI for the resource follows the base URI, https://MyDomainName.my.salesforce.com.

Some of the endpoints will require authentication, depending on the status of your account. Paying clients can access specifically allocated endpoints, while free users may not. The endpoint that requires authentication has a lock icon next to the method of a particular operation. Below is the brief meaning of the locks:

One 🔒 means the user will need to have authenticated within the last few days to make a request.
Two 🔒🔒 means the user will need to have authenticated within the last few minutes to make a request.
No locks mean anybody can make a request.




For example, to retrieve basic information about an Account object in version 57.0 use https://MyDomainName.my.salesforce.com/services/data/v57.0/sobjects/Account.

For information about standard and custom objects that you access with sObject resources, see [Object Reference for the Salesforce Platform](https://developer.salesforce.com/docs/atlas.en-us.242.0.object_reference.meta/object_reference/).

Some of these resources are only available if you have the corresponding package installed or have the corresponding feature enabled.

### Stores Resource

Clients can create, update and delete stores using this endpoint. Given its unique id, they can also get a single store or a list of all stores. 

Method|Endpoint |Description
-- | -- | --
GET | /store | Get a list of all stores.
POST| /store | Create a store.
GET| /store/{id} | Get a single store, given its unique id.
DELETE| /store/{id} | Delete a store, given its unique id.

### How to Create a store

#### Request

##### Properties for creating a store

Operation | POST/url_base{{store}}
-- | --
Parameters | Not Required
requestBody | Required

#### Example

`POST /store {"name": "My Store"}`

#### Response 

- `201 Created`
`{"name": "My Store", "items": []}`

![201-created](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/201-created.1.png)

#### Default Response Errors

``{``
  ``"errors": {},``
  ``"status": "string",``
  ``"code": 0,``
  ``"message": "string"``
``}``

### How to Retrieve all stores and their items

#### Request:

`GET /store`

#### Response:

`{`
    `"kurro-stores": [`
        `{`
            `"name": "Kurro-Midrand",`
            `"items": [`
                `{`
                    `"name": "IEB Life Science Gr11",`
                    `"price": 175.50`
                `}`
            `]`
        `}`
    `]`
`}`

### How to Get a particular store

#### Request:

`GET /store/My Store`

#### Response:

``{``
    ``"name": "My Store",``
    ``"items": [``
        ``{``
            ``"name": "Chair",``
            ``"price": 175.50``
        ``}``
    ``]``
``}``


*** Sample Code: `@blp.arguments(StoreSchema)`
    `@blp.response(201, StoreSchema)`
    `def post(cls, store_data):`
        `store = StoreModel(**store_data)`
        `try:`
            `db.session.add(store)`
            `db.session.commit()`
        `except IntegrityError:`
            `abort(`
                `400,`
                `message="A store with that name already exists.",`
                `)`
        `except SQLAlchemyError:`
                `abort(500, message="An error occurred creating the store.")`
        `return store`
    




## Here is the link to the [sample code](https://ladivinefreelancewriters.wordpress.com/2022/11/15/flask-smorest-for-more-efficient-development/)

#### Default Errors:

`{`
  `"errors": {},`
  `"status": "string",`
  `"code": 0,`
   `"message": "string"`
`}`


## Items Resource

Clients can create items, given their name and price in the body request. They can get a list of all items in all stores; delete and update items.

Method | Endpoint | Description
-- | -- | --
🔒GET | /item | Get a list of all items in all stores.
🔒🔒POST | /item | Create a new item, given its name and price in the body of the request.
🔒GET | /item/{id} | Get information about a specific item, given its unique id.
PUT | /item/{id} | Update an item given its unique id. The item name or price can be given in the body of the request.
🔒DELETE | /item/{id} | Delete an item given its unique id.

### How to Create items in a store

#### Request:

`POST /store/My Store/item {"name": "Chair", "price": 175.50}`

#### Responses 

`{"name": "Chair", "price": 175.50}`

### Get only items in a store

#### Request:

`GET /store/My Store/item`

#### Response:

`[`
    `{`
        `"name": "Chair",`
        `"price": 175.50`
    `}`
`]`


## Tags Resource

Method | Endpoint | Description
-- | -- | --
GET | /store/{id}/tag | Get a list of tags in a store.
POST | /store/{id}/tag | Create a new tag.
POST | /item/{id}/tag/{id} | Link an item in a store with a tag from the same store.
DELETE | /item/{id}/tag/{id} | Unlink a tag from an item.
GET | /tag/{id} | Get information about a tag given its unique id.
DELETE | /tag/{id} | Delete a tag, which must have no associated items.

## Users Resource

Method | Endpoint | Description
-- | -- | --
POST | /register | Create user accounts given an email and password.
POST | /login | Get a JWT given an email and password.
🔒POST | /logout | Revoke a JWT.
🔒POST | /refresh | Get a fresh JWT given a refresh JWT.
GET | /user/{user_id} | (dev-only) Get info about a user given their ID.
DELETE | /user/{user_id} | (dev-only) Delete a user given their ID.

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

### HTTP STATUS CODE SUMMARY
![HTTPS Status Code Summary - final](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/HTTPS%20Status%20Code%20Summary-final.png)

## Error Types
![401 Unauthorized](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/Kurro%20Api%20Errors.png)

### Attributes
Below is the list of possible error attributes that the Kurro API can return: 

![Error Attributes](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/API%20Errors.png)

## Handling Errors
Our client libraries can produce various errors when creating stores and items in stores, such as authentication errors,  IntegrityError for when a client attempts to create a store with a name that already exists, incorrect data types, invalid parameters, and SQLAlchemyError for anything else.   

Related guide: [Error Handling](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/Handling-Errors)

# Idempontent Requests

Updating models with SQLAlchemy
A frequent operation in REST APIs is the "upsert", or "update or insert".

This is an idempotent operation where we send the data we want the API to store. If the data identifier already exists, an update is done. If it doesn't, it is created.

This idempotency is frequently seen with PUT requests. You can see it in action here:
# Metadata

# Pagination

# Versioning


## 