# Introduction
Zurro  API is a store resource archetype organized around REST with Flask and Python; it has consistent, intuitive, and predictable resource-oriented URLs, allowing clients to perform the following operations: 
* Create and retrieve information about stores.
* Create, retrieve, search for, update, and delete items in those stores.
* Create tags, link them to items, and search for them with specific tags.
* Add user authentication to the client apps using the API. 

Our API applies the anatomy of a Falsk route in two parts 
* the endpoint decorator `@app.get("/store")`, which registers the route's endpoint with Flask. That's the `/store` bit. 
* The function runs and returns [JSON-encoded](JSON-encoded) responses, specific [HTTP](HTTP) response codes, authentication, and nouns. 
*  It can also return anything represented as text (e.g., XML, HTML, YAML, plain text, or almost anything else).

You can utilize this API in development mode to test all the endpoints; the API key obtained to authenticate the requests determines whether the request is in development or production mode. 


# Authentication

# Connected Accounts

# Errors

# Expanding Responses

# Idempontent Requests

# Metadata

# Pagination

# Versioning


