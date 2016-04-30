All Api endpoint routes starts with 

    api/v1


All `POST`, `PUT` request must sent as `x-wwww-form-urlencoded` form data.

#### Authentication
Authentication Header must sent as `Authentication Bearer <accesToken>` with every request

#### API Endpoints
| HTTP Verb    | API End Point                | Fields                |Description        |
|--------------|------------------------------|-----------------------|-------------------|
| GET          |/profile                      |                       |Return logged in users profile.|
| PUT          |/profile                      |fist_name, last_name   |Update profile.|
| PUT          |/profile/change-password      |newPassword, confirmPassword<br>Minimum 3, Max 18 char required.|Update Password.|
| PUT*         |/profile/change-email    |||
| PUT*         |/profile/change-userid    |||


> * Pending implementation