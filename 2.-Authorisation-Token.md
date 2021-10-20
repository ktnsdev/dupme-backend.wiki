## `POST` Login (Authorisation)
> NOTE: Before accessing any APIs, make sure you're accessing them via HTTPS

In order to have the ability to call DUPME API, the client must be authenticated to do so. To call any APIs, the user must provide the JWT token received from the server to the `Authorization` field in the header as a Bearer. To get the token, call the API below.

**`POST /login`**

**Request Body Parameters**
|Name|Value|
|--|--|
| `username` | Admin username |
| `password` | Admin password |

> Do **NOT** hardcode the admin username and password. Try to store them in environment variables in `.env` file. 

**Response Parameters**
|Name|Value|
|--|--|
| `token` | Authorization bearer token (Valid for 1 hour) |

After receiving the token, save the token for calling any APIs. You don't need to request a new token every time you call an API. If the previous token becomes invalid, use this authorisation API again to receive a new token.


## Embedding a Token
Before calling an API, make sure the header of the request has the key `Authorization` with the value `Bearer <token>`. If the token is incorrect and the server responded 401 Unauthorized, re-check whether the header is structured correctly. If everything seems correct, try requesting a new authorisation token and request again.