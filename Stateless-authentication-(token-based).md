Let's define the concepts associated with authentication to understand what has been put in place and why.

## What is a Stateless Authentication?

Stateless Authentication is a way to verify users by having much of the session information such as user properties stored on the client side. It makes identify verification with the backend seamless. Also called **token-based** authentication, stateless authentication is efficient, scalable, and interoperable.

Stateless authentication uses tokens, most often a JSON Web Token, that contain the user and client information. In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned. The server only has to match the token key and cryptographic signature with the information on file, meaning it can do far less work in looking up identity provider information.(1)

### JSON Web Token (JWT)

JWT is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is **digitally signed**.(2) It is used to protect traffic between a **browser** and a specific **back end**.

The JWT is a cryptographically secure means of exchanging information that make stateless authentication possible. The signature certifies that the payload has not been modified (i.e. that is not compromised). Basically, a JWT contains 3 parts:
* **Header** : contains the type of the token, which is JWT, and the signing algorithm being used
* **Payload** : it can hold the user id and the roles of the user 
* **Signature** : it takes the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

Basically, the client application gets a JWT **once authenticated** by a user/password authentication.
It sends all the following requests to the server with the JWT in the HTTP header thanks to Javascript. The server verifies whether the signature corresponds to the payload, and if there is a match, it can trust the content of the payload.

### Where to store JWT?
After a successful authentication, instead of creating a server-side session, a JWT is created for that user and is given to the browser. We do this in the form of setting **two cookies**, each containing a portion of the JWT. A cookie is a name-value pair that is stored in a web browser, and that has an expiry date and **associated domain** (this is important for the following).

## Why we chose to split the JWT over two cookies?

Having the signature in an HTTPOnly cookie means **JavaScript never has access** to the full JWT, which helps avoiding malicious attack. The cookies also contain all information and timeout logic around authentication thereby providing an excellent single source of truth.

JWTs take the following form:
`header.payload.signature 
`
**Cookie 1:**
`header.payload `content with cookie attributes:
* **Secure** cookie: the browser includes the cookie in an HTTP request only if the request is transmitted over a secure channel (typically HTTPS).
* 24 hours expiry (see `EXPIRY_TOKEN_LIFETIME` in [Substra Config](https://github.com/Substra/substra-backend/blob/main/docs/settings.md)).

**Cookie 2:**
`signature` content with cookie attributes:
* **Secure** cookie
* **HTTPOnly** cookie: browser javascript cannot read them

![image](https://user-images.githubusercontent.com/87314184/188854585-6939de11-bdc4-4608-b19e-8d564b1475ac.png)

_Two cookies token authentication mechanism_

### Refresh token

Since access tokens aren’t valid for an extended period because of security reasons, a refresh token helps **re-authenticate** a user without the need for login credentials. The primary purpose of a refresh token is to get **long-term access** to an application on behalf of a particular user. (3) It regrants the access token without bothering the user.

In our code base, we can define a **token usage strategy**, `reuse` or `None`, from the `ExpiryObtainAuthToken` class ([see code](https://github.com/Substra/substra-backend/blob/main/backend/backend/views.py#L17-L37)):
* `reuse`: if the token is expired, it will generate a new one
* `None`: token should be new each time and removes the old one after expiration 

## Cross origin issue and CORS

The **same-origin policy** is a critical security mechanism that restricts how a document or script loaded by one origin can interact with a resource from another origin.(4) Two URLs have the same origin if the **protocol**, **port** (if specified), and **host** are the same for both. 

The issue is that we have remote URLs between the front and the back (two different URLs). If we do nothing, the backend sends back cookies but the frontend receives cookies from another URL and does not save them.

Here comes the **CORS (Cross-origin resource sharing) policy**. CORS is a mechanism that allows interaction with resources hosted on different domains. 
The solution is to tell the backend to send the cookies to `node-1.com` and **to all subdomains**. In fact, there is a **common part** in the URLs between the front and the backend, that we have to set with the **common host domain** parameter (which looks at the common part and the not common ones).

### Django Cors Headers

CORS is a security feature designed to protect the user from malicious websites. In this case, the protection is to allow only **specific domains** to perform CORS requests. Thus, back-end servers require the proper configuration to accept such requests. Luckily, in Django there is already a **module** that is easy to install and configure to allow CORS requests and avoid errors : **Django Cors Headers**.(5)

### Enabling CORS in Django

See the documentation to install the module(5). You must activate these two parameters for the module to work properly.
* `CORS_ORIGIN_WHITELIST`: is the list of **origins authorized** to make requests
* `CORS_ALLOW_CREDENTIALS`: is a true or false value. So, its value determines whether the server allows **cookies** in the cross-site HTTP requests. It must be set to **true** in order for auth to work.

Note that backend and frontend served from different **hosts** will never be able to communicate.

For more information, see the [Substra CORS](https://github.com/Substra/substra-backend/blob/main/docs/settings.md#cors-settings) settings.

## Sources

- (1) hypr.com - Link to [source](https://www.hypr.com/stateless-authentication/#:~:text=Stateless%20Authentication%20is%20a%20way,efficient%2C%20scalable%2C%20and%20interoperable)
- (2) Introduction to JSON Web Tokens from jwt.io - Link to [source](https://jwt.io/introduction/)
- (3) Login Radius Blog - Link to [source](https://www.loginradius.com/blog/identity/refresh-tokens-jwt-interaction/)
- (4) Same origin policy from Mozilla Documentation - Link to [source](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- (5) django-cors-headers module from Github - Link to [source](https://github.com/adamchainz/django-cors-headers)
