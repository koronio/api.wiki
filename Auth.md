## Auth
All routes starts with `api/v1/auth` .

#### Register a new user
> Method: post <br/>
> URI: `api/v1/auth/register`<br/>
> Post Parameters: [email, userid, password, first_name, last_name]

#### Signin
> Method: post <br/>
> URI: `api/v1/auth/signin`<br/>
> Post Parameters: [email, password]

| HTTP Verb    | API End Point        | Fields        |Description        |
|--------------|----------------------|---------------|-------------------|
| POST         |api/v1/auth/register  |......         |Register/Singup a new user|
