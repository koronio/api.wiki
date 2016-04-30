All Api endpoint routes starts with 

    api/v1


All `POST`, `PUT` request must sent as `x-wwww-form-urlencoded` form data.

#### Authentication
Authentication Header must sent as `Authentication Bearer <accesToken>` with every request

#### API Endpoints
| HTTP Verb    | API End Point                | Fields                |Description        |
|--------------|------------------------------|-----------------------|-------------------|
| GET          |/package                      |                       |Return all packages|
| GET          |/package/:id                  |                       |Return a specific package|
| POST         |/package/:id/subscribe        |packageQty             |Subscribe to the package |

> * more routes coming soon.