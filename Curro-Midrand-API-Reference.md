# Introduction
Kurro API (****Flask with Python****) enables developers to quickly and efficiently build powerful **store-related applications** using well-defined **resources** and **parameters**, providing an easy-to-use interface for performing all significant CRUD operations. It uses a simplified version of the Representational State Transfer ([REST](https://en.wikipedia.org/wiki/Representational_state_transfer)) architecture to allow for easy integration with other applications and services. Accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes.

Kurro API also provides [authentication](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs), authorization, and encryption tools, ensuring that data is secure and restricts access to authenticated users only. It also offers robust logging capabilities for tracking API usage and performance. These features make Kurro API an excellent choice for developers seeking to quickly and easily build store-related applications.

Clients can use this API in production mode to access live data and services. The [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) acquired to authenticate the requests determines whether the request is in development or production mode.

For general documentation on the latest version of the Kurro API, please visit our developer portal at [Kurro developer’s portal](developers.kurro.com). The portal contains comprehensive documentation on the API and its features and endpoints. Likewise, tutorials and sample codes are available to help you get started.

# How to Access Kurro API
To interact with the API, you must generate an access token using the secret key from the Kurro dashboard. Once you have the access token, you can make API calls to the Kurro API.  

To get the secret key, users must register at [api.kurro.dashboard](https://ladivinefreelancewriters.wordpress.com/2022/11/14/rest-api-with-python-and-flask/).

#### Example: 
To get a list of all your rules, you can use the Kurro Stores REST API [BASE URL](https://api.kurro.com/v1/), then API call: /GET [secret keys](https://api.kurro.io/v1/).

# Authentication
Our API uses JSON Web Tokens ([JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs)) to authenticate the user and grant access to the requested resources. Clients sign the JWTs using the [secret key](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs) (username and password). The API also uses the [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) to track the user's activity, log any changes made to the resources, and generate an audit log of all processed requests.

### Sample Code for JWTs

```python api = Api(app)
    app.config["JWT_SECRET_KEY"] = "zamazoe"
    jwt = JWTManager(app)
``` 
### Example: Authentication
Here is an example of how you can get an access token from the Kurro API: 

### Sample Request
POST https://api.kurro.com/login

#### Request Body - Required 

```js 
{ 
        "username": "zamazoe",
        "password": "1234"
 }
``` 
### Sample Response
#### Status Code - 200 OK Success

```json 
{
 "access_token": 
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6dHJ1ZSwiaWF0IjoxNjc2MzcyMDUyLCJqdGkiOiJhODBjNTRiMy0yNDdhLTRhNmQtYjY1ZS1iYTAwNjUwOTJjMzIiLCJ0eXBlIjoiYWNjZXNzIiwic3ViIjoxNSwibmJmIjoxNjc2MzcyMDUyLCJleHAiOjE2NzYzNzI5NTIsImlzX2FkbWluIjpmYWxzZX0.MgZH138v7wIE87ecghvKr033btqBMvWCiGhfPxSazWU",
}
```
### Token Refreshing
To refresh an access token, users must send a POST request to the /refresh endpoint with their refresh token in the body. The API will then respond with a new access token and [refresh token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/refresh-token). The user can then access the API end using the new access token.

````json
{ "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6dHJ1ZSwiaWF0IjoxNjc2MzcyMDUyLCJqdGkiOiJhODBjNTRiMy0yNDdhLTRhNmQtYjY1ZS1iYTAwNjUwOTJjMzIiLCJ0eXBlIjoiYWNjZXNzIiwic3ViIjoxNSwibmJmIjoxNjc2MzcyMDUyLCJleHAiOjE2NzYzNzI5NTIsImlzX2FkbWluIjpmYWxzZX0.MgZH138v7wIE87ecghvKr033btqBMvWCiGhfPxSazWU",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6dHJ1ZSwiaWF0IjoxNjc2MzcyMDUyLCJqdGkiOiJhODBjNTRiMy0yNDdhLTRhNmQtYjY1ZS1iYTAwNjUwOTJjMzIiLCJ0eXBlIjoiYWNjZXNzIiwic3ViIjoxNSwibmJmIjoxNjc2MzcyMDUyLCJleHAiOjE2NzYzNzI5NTIsImlzX2FkbWluIjpmYWxzZX0.MgZH138v7wIE87ecghvKr033btqBMvWCiGhfPxSazWU"
}
````
### Conclusion
Users must process all API requests over [HTTPS](https://en.wikipedia.org/wiki/HTTPS). Calls made over plain HTTP will fail. API requests without authentication will also fail. All API calls must include an access token in the request header. The upcoming version of this API will use an API key for authentication and authorization.

# Overview of Kurro Objects and Fields
## API Objects
The Kurro REST API uses the SQLAlchemy ORM Library to create database models and objects representing the data stored in the database. The SQLALchemy models help map the Python classes to database tables and columns and turn the Python objects of those classes into specific rows. See the example shown below:
 
### Sample Code - SQLAlchemy Models
```python
from db import db
class StoreModel(db.Model):
    __tablename__ = "stores"

    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(80), unique=True, nullable=False)
    items = db.relationship("ItemModel", back_populates="store", lazy="dynamic", cascade="all, delete")
    tags = db.relationship("TagModel", back_populates="store", lazy="dynamic")
```
The Python objects are then used to create [Kurro resources](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference/_edit#kurro-core-resources)  and endpoints that enable interactions with the stored data, thus allowing developers to query the database efficiently and return the results in a format that a client application can consume; create new records, read, update existing records, and delete data from the database; create authentication and authorization mechanisms to ensure only **officially** users can access the data.

### Objects Methods
Our API uses the Flask-Smorest MethodView class and Blueprints to define the methods for handling HTTP requests, such as GET, POST, PUT, PATCH, and DELETE, allowing developers to create a view for multiple endpoints; by transforming the API into small segments. These methods also provide a way to define the parameters needed to process the API calls and techniques for parsing, manipulating, and customization of the data returned from the server.   
### HTTP Request Methods
This describe the HTTPS Objects methods used by the Kurro API. 

|HTTP Method| Description|
|:---|:---|
|GET|  retrieves resources|
|POST|submits new data to the server|
|PUT|updates existing data|
|DELETE|removes data|

### Sample Code - Flask-Smorest and Blueprints 
This sample demonstrates the implementation of Flask-Smorest Blueprints and MethodView class.
```python
blp = Blueprint("stores", __name__, description="Operations on stores")
# Blueprint issued to divide the api into small segments.

@blp.route("/store/<int:store_id>")
class Store(MethodView):
    @blp.response(200, StoreSchema)
    def get(self, store_id):
        store = StoreModel.query.get_or_404(store_id)
        return store

    def delete(self, store_id):
        store = StoreModel.query.get_or_404(store_id)
        db.session.delete(store)
        db.session.commit()
        return {"message": "Store deleted"}, 200
```
## Data and Field Types
### Primitive Data Types
Kurro primitive fields(data types) assists developers in creating effecient and reliable APIs that can handle a range of requests and responses, they also a play a significant role in creating models such as SQLAlchemy models and structures for storing data and creating endpoints for users to interact with the API.
 
When working with Kurro Flask REST API primitive fields, it is important to ensure that the correct types of data are used in requests and responses. If incorrect types of data are used, it can lead to errors and unexpected behaviors in the API. Additionally, it is important to validate user input to ensure that the data is valid and can be used by the API. Below is the table showing primitives data types used in a Kurro API: 

|Value| Description|
|:---|:---|
|Integer|An integer field, which stores numerical values.|
|String| A basic string field, which can be of any length.|
|Float|A floating point field, which stores decimal values.|
|Boolean| Represents a boolean value (True or False).|
|List|A list field, which can contain multiple values.|
|Nested|a complex data structure that contains one or more primitive fields, as well as other nested data types.|

### Schemas
The Kurro API uses Marshmallow schemas (Python Marshmallow library) to define the fields of the data structure, validate, serialize, and deserialize data and generate documentation, ensuring that data sent to and from the server meets specific criteria. The schema maps each field of the data to a corresponding Python data type, and defines how the data should be converted between the two formats; for an example, maps incoming data from a request to a Python object and to convert Python objects to JSON or other formats for the response. 

### API Field Properties
Kurro API uses the Marshmallow schema to define field properties used to specify the structure and validation rules for the input data received in requests or output data returned in responses. Each field has a set of properties that determine how the field behaves during serialization or deserialization.

### Here are Marshmallow Fields Properties Used By Kurro API:
|Property|Description|
|:---|:---|
|```required```| Determines whether the field is required or optional. If a required field is missing during serialization, an error is raised. If a required field is missing during deserialization, the field is set to None.|
|```load_Only```|Specifies whether the field should be ignored during serialization.|
|```dump Only```| Specifies whether the field should be ignored during deserialization.|

### Here's an Example:
```python
class ItemSchema(PlainItemSchema):
    store_id = fields.Int(required=True, load_only=True)
    store = fields.Nested(PlainStoreSchema(), dump_only=True)
    tags = fields.List(fields.Nested(PlainTagSchema()), dump_only=True)
``` 

### Field Types
Kurro has also define field that are used in the API: 
|Field Type|Description|
|:---|:---|
|name| The name field type is typically a string field type that is used to store a item, tag and store names|
|price|The price field type is typically a numerical field type that is used to store the cost of a product or service. In Kurro API, price field is the float|
|store_id|The store_id field type is typical an integer field type that is used to store the store identifiers|
|id|The id field type is typical an integer field type that is typically used as a uniquue indentifier for each record in a databse table|
|store| is a typical a string data type, contains the text-based information of the store name|
|tags|tags field type can be represented as nested or a list data field type that allows users to assign one or more lables or keywords to a particular item or store|
|items| is a typical list field type that allows users to input a list of items|
|username| is typical a string data type field used as part of authentication|
|password| is typical a string field data type that allows users to enter a secret combination of characters, typically used to authenticate their identity and provide access to secure content or functionality.|
|email| An "email" field type is a string data field that allows users to enter their email address, a unique identifier used for electronic communication.|
|message|A "message" field type is a string data field that allows users to input a text message or comment, typically in a free-form format.

### System Fields
In Flask, system fields are the fields that are automatically generated by the framework and included in the API responses. These fields provide additional information about the response and can be used by clients to make further requests or to handle errors.

#### System fields in Kurro Flask API systems include:
|Field|Type|Description|
|:---|:---|:---|
|status|string|The HTTP status code of the response (e.g., 200 for successful requests, 400 for bad requests, etc.)|
|message|string| A message providing additional information about the response.|
|timestamp|date| The time at which the response was generated.|
|version|integer| The version of the API being used.|
|error|string| An error message or code that indicates the reason for a failed request.|
|content-type|string| The format of the response (e.g., JSON, XML, etc.)|
|etag|integer| An entity tag that can be used to determine if a response has changed since the last request.|
|location|string| The URL of a newly created resource.|
|cache-control| string|Information about how the response can be cached.|

### Frequently Occuring Fields
there are certain fields that are commonly included in responses to provide useful information to clients. Here are some of the most frequently occurring fields:
|Field|Type|Description|
|:---|:---|:---|
|id|integer| A unique identifier for a resource.|
|name|string| The name of a resource|
|description|string| A brief description of a resource|
|created_at|Date| The timestamp at which a resource was created|
|updated_at|Date| The timestamp at which a resource was last updated|
|href|URL| The URL of a resource|
|links|URL|A list of related resources or actions that can be performed on a resource
|metadata|String| Additional metadata about a resource|
|error|String| An error message or code that indicates the reason for a failed request|
|pagination|String| Information about pagination for long lists of resources|

# API Errors
Kurro uses standard HTTP response status codes to indicate the success or failure of an API request along with the abort function from Flask-Smorest, which helps with writing tailored messages for each error. Kurro also uses the JSON API specification to format its responses. That helps ensure that all responses are consistent and easy to parse.

### Examples

```python
@app.get("/store/<string:store_id>") 
def get_store(store_id):
   try: 
      return stores[store_id] 
  except KeyError: 
                abort(404, message="Store not found.")
```

```python 
@app.get("/item/<string:item_id>") 
def get_item(item_id): 
   try:
      return items[item_id]
  except KeyError: 
                abort(404, message="Item not found.")
```
Status codes in the 2xx range indicate success or successfully created. In contrast, the 4xx indicates an error that failed because the user did not provide appropriate information for that specific request (e.g., message="A store with that name already exists.", message="Admin privilege required." etcetera). Status codes in the 5xx range indicate an error with Kurro's servers (e.g., message="An error occurred while inserting the item) - this kind of error barely occurs.

## Kurro API HTTP status Codes

#### **HTTP Status Code Summary** Fix this not correct!

|Code|Status|Description|
|:---:|:---|:---|
|200|OK|success|
|201|OK|Successfully – Created store, or an item in store.|
|400|Bad Request| Ensure 'price', 'store_id', and 'name' are included in the JSON payload."|
|401|Unauthorized|Here is an elaborative list of [possible 401 errors](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/API---Overview).|
|404|Not Found|Store or Item not found.|
|405|Method Not  allowed|Refer to the code.|
|409|Conflict|Store not found or Item not found.|
|422|Unprocessable Entity|A user with that username or email already exists.|
|500|Internal Server|An error occurred while inserting the item|

### Error Types

|Code|Status|Description|
|:---:|:---:|:---|
|401|Unauthorized|- Admin privilege required.|
|||- Invalid credentials.|
|||- The token has been revoked,"error": "token_revoked."|
|||- The token is not fresh, * error": fresh_token_required."|
|||- The token has expired, "error": "token_expired."|
|||- Signature verification failed, "error": "invalid_token."|
|||- Request does not contain an access token, "error":"authorization_required."|

### Attributes

**Below is the list of possible error attributes that the Kurro API can return:**
|Name|Type|Description|
|:---:|:---|:---|
|type|string|The type of error returned related to api_error, idempotency errors, and invalid request parameters.|
|code|string|A short string indicating the error code reported such as authentication- required, email-invalid or idempotency_key_in-use.|
|message|string|Returns an error 400 and a message telling the client what went wrong.(e.g., message="Bad request. Ensure 'price', 'store_id', and 'name' are included in the JSON payload.")|
|param|string|If the error is parameter-specific, the parameter related to the error. For example, you can use this to display a message near the correct form field.|

## Handling Errors

Our client libraries can produce various errors when creating stores and items in stores, such as authentication errors, IntegrityError for when a client attempts to create a store with a name that already exists, incorrect data types, invalid parameters, and SQLAlchemyError for anything else, an existing, or an invalid query.

See related guide: [Error Handling](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/Handling-Errors).

# Expanding Responses

# Idempotent Requests
Kurro API does not explicitly handle idempotent requests; Flask_Smorest's built-in schema validation process offers features that make your API endpoint design idempotent; by ensuring that requests contain all required fields, which helps in preventing accidental changes to the server state.
 
Here's an Example: 
```python
class ItemUpdateSchema(Schema):
    name = fields.Str()
    price = fields.Float()
    store_id = fields.Int()
```
PUT requests usually feature idempotency; hence, implementing marshmallow schemas prevents an idempotent operation where clients send the API data they want to store. If the data identifier already exists, the API updates, but if it doesn’t; then it creates it. (****Please revise this!!****)

# Metadata


# Pagination
The API does not include definitions for pagination; the Flask_Smorest extension included in the Flask API provides Swagger-UI with built-in support for pagination, making it easier to document and test your APIs. It also uses the same marshmallow schemas you use for API validation, and some simple decorators```(@blp.repsonse)``` in your code to generate the documentation.

### Here’s the sample code for retrieving a list of all items in the store: 
```python
@blp.route("/item")
class ItemList(MethodView):
    @jwt_required()
    @blp.response(200, ItemSchema(many=True))
    def get(self):
        return ItemModel.query.all()
```

### The endpoint: To Retrieve the List of All Items: 
GET https://api.kurro.com/item

#### This table represents the pagination for your API documentation: ?? 
|total | integer
|:--- |:---|
total_pages | integer
first_page | integer
last_page | integer
page | integer
previous_page | integer
next_page | integer

# Kurro Core Resources
A resource in the Kurro REST API is an endpoint you can configure with parameters, enabling you to perform CRUD operations with objects and use them in policy rules. Requests to the endpoints result in responses containing information in either JSON (default) or XML format.

The core resources of the Kurro Stores REST API comprise the following list:

* Stores

* Items

* Tags

* Users

These resources provide the foundation for the API and allow users to access and manipulate data related to stores, products, and customers. Some endpoints in these resources will require authentication depending on your account status; the paying clients can access specifically allocated endpoints, while free users may not. The endpoint that requires authentication has one or two lock icons next to the operation method.

### The following table lists the meaning of the locks:

Endpoint Status|Description|
|:---|:---|
|No Lock| No authentication required|
| One 🔒 Lock|Authentication is required. To make a request, the user must have authenticated within the last few days.|
|Two 🔒🔒Locks| Authentication is required, and the user must have a paid subscription.|

## Kurro API Resources & Endpoints
This section presents a detailed list of supported resources and endpoints; an overview of objects, fields, and headers that this API accepts.

## Kurro Stores REST API Headers 
Kurro Stores REST API headers will vary based on the type of request. Usually, the headers comprise the list mentioned below: 

* Content-Type: The type of content being sent in the request. 
* Authorization: The authentication credentials for the user making the 
* Accept: The type of response expected from the server.

## Resources - Stores
The store resource allows clients to perform all significant CRUD operations. The following table lists each endpoint's method and the base URL and provides a brief description. In each case, the URI for the resource follows the base URI, https://api.kurro.com/.

Method | Endpoint | Description
|:--- |:--- |:---|
GET |/store | Get a list of all stores.
POST |/store | Create a store.
GET |/store/{id} | Get a single store, given its unique id.
DELETE |/store/{id} | Delete a store, given its unique id.

## Example: 
### How to Add Stores
* This is an example of how to add stores to a web application, each with a name and a list of stocked items.
* This demonstrate the request and the response structure
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **POST**.

###  Sample Code
```python
@blp.route("/store") # flask methodview to create a class
class StoreList(MethodView)
    @blp.arguments(StoreSchema)
    @blp.response(201, StoreSchema)
    def post(cls, store_data):
        store = StoreModel(**store_data)
        try:
            db.session.add(store)
            db.session.commit()
        except IntegrityError:
            abort(
                400,
                message="A store with that name already exists.",
                )
        except SQLAlchemyError:
                abort(500, message="An error occurred creating the store.")
        return store
```

### URL
This is the BASE URL for Kurro Stores REST API.

POST https://api.kurro.com/store

### Headers
This table lists the header types accepted by this API.

|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access token|Required|See Authorization section|
|Content-Type|The format of the data type|Required|Object|
|Accept|The format of the returned data|required|application/json|

### POST or PUT Body - Required
Add a store name.

### Sample Request
POST https://api.kurro.com/store

- Bearer: {access token}
- Content-Type: object
- Accept: Application/json

```json
{
    "name": "string"
}
```
### Response
This table lists varoius types of parameters returned by the response body.

|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|tags[top level]|category of items and stores|Array|
|id|tag id|number|indentation under tags|
|name|name of the tags|string|indentation under tags|
|items [second level]|The items in a store| Array|
|price| The item price| number|indentation under items|
|id| The item id| integer|indentation under items|
|name| The item name| string|indentation under items|
|id| The store id| integer|
|name| The store name|string|

### Sample Response
##### Status Code: 201 - Successfully Created
```json
{
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "items": [
    {
      "price": 0,
      "id": 0,
      "name": "string"
    }
  ],
  "id": 0,
  "name": "string"
}

```

### Status Code for Responses{**FIX THIS!!**}
This table outlines the expected responses and potential error codes. 
 
|Code|Description|Notes|
|:---:|:---|:---|
|200|OK|Successful|
|201|OK|Successful Created|
|409|Conflict|Store with that name already exists|
|405|Method Not Allowed|
|422|Unproccessable Entity|

## Resource - Items
The Items (stock) resource provides access to a collection of items in the store. It allows users to view, create, update, and delete items from the store. The API also provides methods for searching and filtering items and strategies for sorting. The resource has a systematic hierarchical structure, with each item having a unique identifier and associated data.

The following table lists each endpoint's method and base URL and provides a brief description. In each case, the URI for the resource follows the base URI, https://api.kurro.com/.

Method | Endpoint | Description|
|:--- |:--- |:---|
🔒GET |/item | Get a list of all items in all stores.
🔒🔒POST |/item | Create a new item, given its name and price in the body of the request.
🔒GET |/item/{id} | Get information about a specific item, given its unique id.
PUT |/item/{id} | Update an item given its unique id. The item name or price can be given in the body of the request.
🔒DELETE |/item/{id} | Delete an item given its unique id.

## Examples: 

### 1. How to Add Items to a Store
* Here is an example of how to add a stock of items to a store. The items must include a name, price and store id.
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **POST**.        

### Sample Code
```python
@blp.route("/item")
class ItemList(MethodView):
    @jwt_required(fresh=True)
    @blp.arguments(ItemSchema)
    @blp.response(201, ItemSchema)
    def post(self, item_data):
        item = ItemModel(**item_data)

        try:
            db.session.add(item)
            db.session.commit()
        except SQLAlchemyError:
            abort(500, message="An error occurred while inserting the item.")
        return item
```

### URL 
This is the BASE URL for Kurro Stores REST API.

POST https://api.kurro.com/store/Kurro02%Stores/item/

### Headers
This table lists the header types accepted by this API

|Header Name | Description | Required | Values|
|:--- |:--- |:--- |:---|
|Bearer | Access token | Required | See Authorization section|
|Content-Type | The format of the data type | Required | Array|
|Accept | The format of the returned data | required | application/json|

### POST or PUT Body
Create an item in-store {Kurro Stores}

### Sample Request

POST https://api.kurro.com/store/Kurro02%Stores/item/

- Bearer: {access token}
- Content-Type: Object
- Accept: Application/json

```json
{
  "price": 0,
  "name": "string",
  "store_id": 0
}
```
### Response 
This table list the type of parameters returned from the response body. 

|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|price|The item price|number|
|name|The item name|string|
|id|The item unique id|integer|
|tags|The item tags|Array|
|id| The item tag unique id|integer| indentation under tags|
|name|The item tag name|string| indentation under tags|
|store|The store for the items|object|
|id| The store unique id|integer|indentation under store|
|name| The store name|string|indentation under store|

### Sample Response
##### Status Code: 201 - Successfully Created
```json
{
  "price": 0,
  "name": "string",
  "id": 0,
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "store": {
    "id": 0,
    "name": "string"
  }
}
```

## 2. How to Retrieve a List of All Items in a Store ?
* The following example shows how to retrieve a list of all items added to the store.
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **GET**. 

### Sample Code
```python
@blp.route("/item")
class ItemList(MethodView):
    @jwt_required()
    @blp.response(200, ItemSchema(many=True))
    def get(self):
        return ItemModel.query.all()
```

### URL 
GET https://api.kurro.com/item

### Query Parameters - Not Required
### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access Token|Required|See authentication section|
|Accept|The format of the returned data|Optional|application/json, application/xml, the default is application/json|

### Sample Request
GET https://api.kurro.com/item

- Bearer: {access token}
- Accept: application/json

### Response
This table list the type of parameters returned from the response body.

|Element| Description|Type|Notes|
|:---|:---|:---|:---|
|price|The item price|number|
|name|The item name|string|
|id|The item id|integer|
|tags[second level]|The item tag name|array|
|id|The item tag id|integer| indentation under tags|
|name| The item tag name|string|indebnation under tags|
|store [lower level]|information about the store|object|
|id| The store id| integer| indentation under store|
|name| The store name| string| indentation under store|

### Sample Response
##### Status Code: 200 - Success
```json
[
  {
    "price": 0,
    "name": "string",
    "id": 0,
    "tags": [
      {
        "id": 0,
        "name": "string"
      }
    ],
    "store": {
      "id": 0,
      "name": "string"
    }
  }
]
```

## 3. How to Retrieve an Item with A Speicific ID??
* This shows an example of how to retrieve an item in store using a its given id.
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **GET**. 

### Sample Code
```python
@blp.route("/item/<int:item_id>")
class Item(MethodView):
    @jwt_required()
    @blp.response(200, ItemSchema)
    def get(self, item_id):
        item = ItemModel.query.get_or_404(item_id)
        return item
```

### URL 
GET https://api.kurro.com/item/{item_id}
where {item_id} is the ID of the item (product) in a store

### Path Parameters
|Parameter|Description|Type|Required|
|:---|:---|:---|:---|
|item_id|The item unique id|integer|required|

### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access token|Required|See Authorization section|
|Accept|The format of the returned data|Required|application/json|

### Sample Request
GET https://api.kurro.com/item/{item_id}
Bearer: {access token}
Accept: application/json

### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|price| The item price|number|
|name|The item name|string|
|id| The item unique id| integer|
|tags|The item tags|Array|
|id| The item tag unique id| integer| indentation under tags|
|name| The item tag name|stirng| indentation under tags|
|store| The store which the items belong|Object|
|id| The store unique id|integer| indentation unde store|
|name|The store name| string| indentation under store|

### Sample Response
##### Status Code: 200 - Success
```json
{
  "price": 0,
  "name": "string",
  "id": 0,
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "store": {
    "id": 0,
    "name": "string"
  }
}
```

### Status Code for Responses{**FIX THIS!!**}
This table outlines the expected responses and potential error codes. 
 
|Code|Description|Notes|
|:---:|:---|:---|
|200|OK|Successful|
|201|OK|Successful Created|
|409|Conflict|Store with that name already exists|
|405|Method Not Allowed|
|422|Unproccessable Entity|

## Resource - Tags
The Kurro API allows developers to access and integrate the functionality of tags with other applications and websites. The API allows users to create, delete, and manage tags and tag groups. It also enables users to perform searches and filtering.

The following table lists each endpoint's method and base URL and provides a brief description. In each case, the URI for the resource follows the base URI, https://api.kurro.com/.

|Method | Endpoint | Description|
|:--- |:---|:---|
GET |/store/{id}/tag | Get a list of tags in a store.
POST |/store/{id}/tag | Create a new tag.
POST |/item/{id}/tag/{id} | Link an item in a store with a tag from the same store.
DELETE |/item/{id}/tag/{id} | Unlink a tag from an item.
GET |/tag/{id} | Get information about a tag given its unique id.
DELETE |/tag/{id} | Delete a tag, which must have no associated items.

## Examples: 

### 1. How to Add Tags to the Store Items
* Here is an example of how to add tags to items stocked in a store. 
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **POST**.       

### Sample Code
```python
@blp.route("/store/<int:store_id>/tag")
class TagsInStore(MethodView):
    @blp.arguments(TagSchema)
    @blp.response(201, TagSchema)
    def post(self, tag_data, store_id):
        if TagModel.query.filter(TagModel.store_id == store_id, TagModel.name == tag_data["name"]).first():
            abort(400, message="A tag with that name already exists in that store.")

        tag = TagModel(**tag_data, store_id=store_id)

        try:
            db.session.add(tag)
            db.session.commit()
        except SQLAlchemyError as e:
            abort(
                500,
                message=str(e),
            )

        return tag
```
### URL
POST https://api.kurro.com/store/{store_id}/tag 

### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access token|Required|See Authorization section|
|Content-Type|The format of the data type|Required|Object|
|Accept|The format of the returned data|required|application/json|

### Request body Required
Add tag to stocked items in store

#### Path Parameters
Name | Description|Required|
|:--- |:---|:---|
|store_id| integer|required|  

### Sample Request
POST https://api.kurro.com/store/{store_id}/tag 

- Bearer: {access token}
- Content-Type: Object
- Accept: Application/json

```json
{
  "name": "string",
  "store_id": 0
}
```

### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|items| The list of items in a store|Array|
|name|The item name|string|indentation under items|
|id| The item unique id| integer|indentation under items|
|price|The item price|number|indentation under items|
|store| The store which the items belong|object|second level|
|name| The store name|stirng|indentation under store|
|id| The store id which the items belong|integer|indentation under store|
|name| The store tag name|string|
|id|The store tag id|integer|

### Sample Response
##### Status Code: 201 - Successfully Created
```json
{
  "items": [
    {
      "name": "string",
      "id": 0,
      "price": 0
    }
  ],
  "store": {
    "name": "string",
    "id": 0
  },
  "name": "string",
  "id": 0
}
```
### 2. How to Add Specific Tags for Specific Items
* Here is an example of how to add  specific tags for specific items stocked in a store. {Revise this!}
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **POST**.      

### Sample Code 
```python
    
@blp.route("/item/<int:item_id>/tag/<int:tag_id>")
class LinkTagsToItem(MethodView):
    @blp.response(201, TagSchema)
    def post(self, item_id, tag_id):
        item = ItemModel.query.get_or_404(item_id)
        tag = TagModel.query.get_or_404(tag_id)

        item.tags.append(tag)

        try:
            db.session.add(item)
            db.session.commit()
        except SQLAlchemyError:
            abort(500, message="An error occurred while inserting the tag.")

        return tag
```
### URL
POST https://api.kurro.com/item/{item_id}/tag/{tag_id}

### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access token|Required|See Authorization section|
|Content-Type|The format of the data type|Required|Object|
|Accept|The format of the returned data|required|application/json|

### Request body 
Not required

### Sample Request
POST https://api.kurro.com/item/{item_id}/tag/{tag_id}

- Bearer: {access token}
- Content-Type: Object/path{verify this please!}
- Accept: Application/json

### Path Parameters
Name | Description|Required|
|:---|:---|:---|
|tag_id|integer|required|  
|item_id|integer|required| 

### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|items| The list of items in a store|Array|
|name|The item name|string|indentation under items|
|id| The item unique id| integer|indentation under items|
|price|The item price|number|indentation under items|
|store| The store which the items belong|object|second level|
|name| The store name|stirng|indentation under store|
|id| The store id which the items belong|integer|indentation under store|
|name| The store tag name|string|
|id|The store tag id|integer|

### Sample Response
### Status Code: 201 - Created Successfully

```json
{
  "items": [
    {
      "name": "string",
      "id": 0,
      "price": 0
    }
  ],
  "store": {
    "name": "string",
    "id": 0
  },
  "name": "string",
  "id": 0
}
```

### 3. How to Retrieve Specific Tags for a Particualr Items
* This shows an example of how to retrieve specific tags for particular items.
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: **GET**. 

### Sample Code 
```python
@blp.route("/store/<int:store_id>/tag")
class TagsInStore(MethodView):
    @blp.response(200, TagSchema(many=True))
    def get(self, store_id):
        store = StoreModel.query.get_or_404(store_id)
        return store.tags.all()
```

### URL
GET https://api.kurro.com/store/{store_id}/tag
where {store_id} is the ID of the store

### Query Parameters
Name | Description
|:---|:---|
|store_id|integer(path){double check this part of path/query| 

### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access Token|Required|See authentication section|
|Accept|The format of the returned data|Optional|application/json, application/xml, the default is application/json|

### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|items| The list of items in a store|Array|
|name|The item name|string|indentation under items|
|id| The item unique id| integer|indentation under items|
|price|The item price|number|indentation under items|
|store| The store which the items belong|object|second level|
|name| The store name|stirng|indentation under store|
|id| The store id which the items belong|integer|indentation under store|
|name| The store tag name|string|
|id|The store tag id|integer|
 

### Sample Response
##### Status Code: 201 - Successfully Created
```json
[
  {
    "items": [
      {
        "name": "string",
        "id": 0,
        "price": 0
      }
    ],
    "store": {
      "name": "string",
      "id": 0
    },
    "name": "string",
    "id": 0
  }
]
```
### Status Code for Responses{**FIX THIS!!**}
This table outlines the expected responses and potential error codes. 

|Code|Description|Notes|
|:---:|:---|:---|
|200|OK|Successful|
|201|OK|Tag Successful Created|
|409|Conflict|store or item with that tag name already exists|
|405|Method Not Allowed|
|422|Unproccessable Entity|

## Resource - Users
Kurro API provides a secure way to manage user accounts and access user data. Developers can use this API to create new user accounts, retrieve user information, update user information, and delete user accounts. 

The following table lists each endpoint's method and base URL and provides a brief description. In each case, the URI for the resource follows the base URI, https://api.kurro.com/.

|Method | Endpoint | Description|
|:--- |:---|:---|
POST |/register | Create user accounts given an email and password.
POST |/login | Get a JWT given an email and password.
🔒POST |/logout | Revoke a JWT.
🔒POST |/refresh | Get a fresh JWT given a refresh JWT.
GET |/user/{user_id} | (dev-only) Get info about a user given their ID.
DELETE |/user/{user_id} | (dev-only) Delete a user given their ID.

## Exapmles: 
### 1. How to Add Users to the Stores Database
* This is an example of how to add new users to Kurro API?
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: POST.

### Sample Code
```python
@blp.route("/register")
class UserRegister(MethodView):
    @blp.arguments(UserRegisterSchema)
    def post(self, user_data):
        if UserModel.query.filter(
            or_(
                UserModel.username == user_data["username"],
                UserModel.email == user_data["email"]
            )
        ).first():
            abort(409, message="A user with that username or email already exists.")

        user = UserModel(
            username=user_data["username"],
            email=user_data["email"],
            password=pbkdf2_sha256.hash(user_data["password"]),
        )
        db.session.add(user)
        db.session.commit()
        
        #current_app.queue.enqueue(send_user_registration_email, user.email, user.username)
        queue.enqueue(send_user_registration_email, user.email, user.username)
        return {"message": "User created successfully."}, 201 
```

### URL
POST https://api.kurro.com/register

### Parameters
No parameters required

### Headers 
|Header Name | Description | Required | Values
-- | -- | -- | --
Bearer | Access token | Required | See Authorization section|
Content-Type | The format of the data type | Required |object|
Accept | The format of the returned data |optional| application/json or application/xml. Default is application/json|

### Request Body - POST
New user regestration requires the username, email and password.

### Sample Request
POST https://api.kurro.com/register

- Bearer: {access token}
- Content-Type: Object
- Accept: Application/json

```json
{
  "username": "string",
  "password": "string",
  "email": "string"
}
```
### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|message| The returned confrimation message|string|

### Sample Response 
### Status Code: 201 - Created Successfully
```json
{
  "message": "User created successfully."
}
```
### 2.How to Retrieve Specific Users
* This endpoint will return a list of all users in the system.
* This is an example shows how a specific user using their unique id. 
* [HTTPS](https://en.wikipedia.org/wiki/HTTPS) Method/Operation: GET.

### Sample Code
```python
@blp.route("/user/<int:user_id>")
class User(MethodView):
    """
    This resource can be useful when testing the Flask app.
    We may not want to expose it to public users, but for the
    sake of demonstration in this API, it can be useful
    when we are manipulating data regarding the users.
    """

    @blp.response(200, UserSchema)
    def get(self, user_id):
        user = UserModel.query.get_or_404(user_id)
        return user
```

### URL 
GET https://api.kurro.com/user/{user_id}

### Path Parameters
|Parameter|Description|Type|Required|
|:---|:---|:---|:---|
|user_id|The user unique id|integer|required|

### Headers
|Header Name|Description|Required|Values|
|:---|:---|:---|:---|
|Bearer|Access token|Required|See Authorization section|
|Accept|The format of the returned data|Required|application/json|

### Sample Request
GET https://api.kurro.com/user/{user_id}

* Bearer: {access token}
* Accept: application/json

### Response
|Element|Description|Type|Notes|
|:---|:---|:---|:---|
|username|The user log in name|string|
|password|The user loggin password|string|
|id|The user unique id| integer|

### Sample Response
##### Status Code: 200 - Success
```json
{
  "username": "string",
  "password": "string",
  "id": 0
}
```
### Status Code for Responses{**FIX THIS!!**}
This table outlines the expected responses and potential error codes. 

|Code|Description|Notes|
|:---:|:---|:---|
|200|OK|Successful|
|201|OK|User Successful Created|
|409|Conflict|User with that name already exists|
|405|Method Not Allowed|
|422|Unproccessable Entity|

### Here is the guide for detailed sample code, requests, and responses for all other endpoints under this resource [Kurro developer's portal](https://github.com/ZamaZoe/kurro-developer-portal/wiki/kurro.api.docs).

## API Improvements
To improve this REST API, you will require to add:

* Flask extensions to simplify our code.
* Use Docker to run the API more reliably.
* Use PostgreSQL for data storage.
* Add user authentication.
* Add item tagging.
* Add an admin panel so changing data manually is easier.



            