## Auth
All routes starts with `api/v1` .

#### Register a new user
> Method: post <br/>
> URI: `api/v1/auth/register`<br/>
> Post Parameters: [email, userid, password, first_name, last_name]

#### Signin
> Method: post <br/>
> URI: `api/v1/auth/signin`<br/>
> Post Parameters: [email, password]

| HTTP Verb    | API End Point        | Fields                |Description        |
|--------------|----------------------|-----------------------|-------------------|
| POST         |auth/register  |email, userid, password, first_name, last_name, password|Register/Singup a new user.|
| POST         |auth/signin    |email, password|Sign in to receive an api access token.|