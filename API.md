## API

Browsable API available at:

* `../api/tests/`  - List of tests- GET
* `../api/tests/<ID>` - Test details/delete/edit - GET, PUT, DELETE
* `../api/tests/create/` - POST
* `../api/questions/create/`  - POST
* `../api/answers/create/`  - POST

### USERS
* `../api/users/login`  - POST { "username": "", "password": "" }
* RESPONSE:
* `{
    "token": "",
  *  "user": {
  *      "username": "",
  *      "user_id": ,
   *     "email": "",
   *     "department": "",
    *    "specialization": ""
    }`

* `../api/users/register/`  - POST 
* `../api/users/token-refresh/`  - POST 
* `../api/users/token-verify/`  - POST 

   


