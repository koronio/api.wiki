## Auth
All routes starts with `api/v1` .

| HTTP Verb    | API End Point        | Fields                |Description        |
|--------------|----------------------|-----------------------|-------------------|
| POST         |auth/register  |email, userid, password, first_name, last_name, password|Register/Singup a new user.|
| POST         |auth/signin    |email, password|Sign in to receive an api access token.|