All routes starts with 

    api/v1

end point.

| HTTP Verb    | API End Point                | Fields                |Description        |
|--------------|------------------------------|-----------------------|-------------------|
| POST         |/auth/register  |email, userid, password, first_name, last_name, password|Register/Singup a new user.|
| POST         |/auth/signin    |email, password|Sign in to receive an api access token.|
| POST*         |/auth/forget-password    |email|After receive the email address, if the address is available in our system, a password reset token will be emailed to the email address.|


> * Pending implementation