# Overview

The following API endpoints can be used to programmatically manage authentication.

For details, please see the individual endpoint information within the [API reference](#api-reference) section.

# API reference

## Sign in

### Resource URL

https://shoppy.freeddns.org/api/Auth/sign-in

### Resource Information

Response formats: JSON<br/>
Requires authentication?: No

### Example Request

```
POST https://shoppy.freeddns.org/api/Auth/sign-in
{
  "username": "alice",
  "password": "ILoveC4ts"
}
```

### Example Response

```
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMTg5M2Y3Yi02NDRhLTQyNzEtYTc3YS1lYWFiYTIzMDJiMDQiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoibGV2b3MiLCJqdGkiOiJlZTczMDYyMi0wODhkLTRlZTUtOGI5MC1jZTlmZWZmNzE3ODQiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJ1c2VyIiwiZXhwIjoxNjY5OTg3MTMzLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMDAiLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjQyMDAifQ.pobMNVPpBjXqoZBQB9sskBFp8s51EMp19YdyjwHFerI",
  "refreshToken": "/KFVGCq2MBIiwa5aWJSyVqWHFRwRSD4nlnDKWD94gd9tlA/b/mPdbH1SiBmKWq7nfG59MqBQ625WO1Qh24/QHA==",
  "accessTokenExpiryTime": "2022-12-02T13:18:53Z"
}
```

## Renew authentication

Get a new access token and refresh token pair.

### Resource URL

https://shoppy.freeddns.org/api/Auth/refresh

### Resource Information

Response formats: JSON<br/>
Requires authentication?: No

### Example Request

```
POST https://shoppy.freeddns.org/api/Auth/refresh
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMTg5M2Y3Yi02NDRhLTQyNzEtYTc3YS1lYWFiYTIzMDJiMDQiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoibGV2b3MiLCJqdGkiOiJlZTczMDYyMi0wODhkLTRlZTUtOGI5MC1jZTlmZWZmNzE3ODQiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJ1c2VyIiwiZXhwIjoxNjY5OTg3MTMzLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMDAiLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjQyMDAifQ.pobMNVPpBjXqoZBQB9sskBFp8s51EMp19YdyjwHFerI",
  "refreshToken": "/KFVGCq2MBIiwa5aWJSyVqWHFRwRSD4nlnDKWD94gd9tlA/b/mPdbH1SiBmKWq7nfG59MqBQ625WO1Qh24/QHA==",
}
```

### Example Response

```
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMTg5M2Y3Yi02NDRhLTQyNzEtYTc3YS1lYWFiYTIzMDJiMDQiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoibGV2b3MiLCJqdGkiOiJlZTczMDYyMi0wODhkLTRlZTUtOGI5MC1jZTlmZWZmNzE3ODQiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJ1c2VyIiwiZXhwIjoxNjY5OTg3MTMzLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMDAiLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjQyMDAifQ.pobMNVPpBjXqoZBQB9sskBFp8s51EMp19YdyjwHFerI",
  "refreshToken": "/KFVGCq2MBIiwa5aWJSyVqWHFRwRSD4nlnDKWD94gd9tlA/b/mPdbH1SiBmKWq7nfG59MqBQ625WO1Qh24/QHA==",
  "accessTokenExpiryTime": "2022-12-02T13:18:53Z"
}
```

## Sign out

Signs the user out from the specified session.

### Resource URL

https://shoppy.freeddns.org/api/Auth/sign-out

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
POST https://shoppy.freeddns.org/api/Auth/sign-out
{
  "refreshToken": "/KFVGCq2MBIiwa5aWJSyVqWHFRwRSD4nlnDKWD94gd9tlA/b/mPdbH1SiBmKWq7nfG59MqBQ625WO1Qh24/QHA==",
}
```

### Example Response

_No response body_

## Sign out from all sessions

### Resource URL

https://shoppy.freeddns.org/api/Auth/revoke-all

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
POST https://shoppy.freeddns.org/api/Auth/revoke-all
```

### Example Response

_No response body_

## Create new user

### Resource URL

https://shoppy.freeddns.org/api/Users

### Resource Information

Response formats: JSON<br/>
Requires authentication?: No

### Example Request

```
POST https://shoppy.freeddns.org/api/Users
{
  "username": "steve",
  "password": "Fordmustang1"
}
```

### Example Response

```
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMTg5M2Y3Yi02NDRhLTQyNzEtYTc3YS1lYWFiYTIzMDJiMDQiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoibGV2b3MiLCJqdGkiOiJlZTczMDYyMi0wODhkLTRlZTUtOGI5MC1jZTlmZWZmNzE3ODQiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3JvbGUiOiJ1c2VyIiwiZXhwIjoxNjY5OTg3MTMzLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMDAiLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjQyMDAifQ.pobMNVPpBjXqoZBQB9sskBFp8s51EMp19YdyjwHFerI",
  "refreshToken": "/KFVGCq2MBIiwa5aWJSyVqWHFRwRSD4nlnDKWD94gd9tlA/b/mPdbH1SiBmKWq7nfG59MqBQ625WO1Qh24/QHA==",
  "accessTokenExpiryTime": "2022-12-02T13:18:53Z"
}
```
