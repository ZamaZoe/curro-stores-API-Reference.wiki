# Introduction

Kurro API enables developers to quickly and efficiently build powerful store-related applications using well-defined resources and parameters. Kurro API design provides an easy-to-use interface for creating, reading, updating, and deleting store resources. It uses a simplified version of the Representational State Transfer ([REST](https://en.wikipedia.org/wiki/Representational_state_transfer)) architecture to allow for easy integration with other applications and services. 

Kurro API also provides authentication, authorization, and encryption tools, ensuring that data is secure and access is restricted to authenticated users only. It also offers robust logging capabilities for tracking API usage and performance. These features make Kurro API an excellent choice for developers looking to quickly and easily build store-related applications.

You can also use this API in production mode to access production data and services. You must contact the API provider to get a production API key to make requests in production mode.

For general documentation on the latest version of the Kurro API, please visit our developer portal at [Kurro developer's portal](developers.kurro.com). The portal contains comprehensive documentation on the API and its features and endpoints. Additionally, tutorials and sample codes are available to help you get started.

# How to access Kurro API
Here is the [BASE URL](https://api.kurro.com/v1/ ); you must generate an API key from the Kurro dashboard to access the API. Once you have the API key, you can make API calls to the Kurro API. For example, if you want to get a list of all your rules, you can use the following API call: /GET [API Keys](https://api.kurro.com/v1/rules?api_key=YOUR_API_KEY)
# Authentication
Our API uses JSON Web Tokens ([JWTs](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs)) to authenticate the user and grant access to the requested resources. Clients sign the JWTs using the [secret key](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/JWTs) (username and password). The API also uses the [access token](https://github.com/ZamaZoe/Kurro-dev-ops/wiki/access-token) to track the user's activity and log any changes made to the resources; and also uses the access token to generate an audit log of all processed requests. 

```python api = Api(app)
    app.config["JWT_SECRET_KEY"] = "zamazoe"
    jwt = JWTManager(app)
``` 

```js 
{ 
        "username": "zamazoe",
        "password": "1234"
 }
``` 

### Responses

```200 OK```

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
Users must process all API requests over [HTTPS](https://en.wikipedia.org/wiki/HTTPS). Calls made over plain HTTP will fail. API requests without authentication will also fail. The upcoming version of this API will use an API key for authentication and authorization. All requests must include the API key in the request header.
