## API

##Update 11.03.2017
Documentation available at `../api/docs/`

+

* `../api/users/login`  - POST { "username": "", "password": "" }
* `../api/users/register/`  - POST 
* `../api/users/token-refresh/`  - POST 
* `../api/users/token-verify/`  - POST 



## Old one:
Browsable API available at:

* `../api/tests/`  - List of tests- GET
* `../api/tests/<ID>` - Test details/delete/edit - GET, PUT, DELETE
* `../api/tests/create/` - POST
* `../api/questions/create/`  - POST
* `../api/answers/create/`  - POST

### USERS

* `../api/users/login`  - POST { "username": "", "password": "" }
* `../api/users/register/`  - POST 
* `../api/users/me`  - GET - Get logged user data
* `../api/users/`  - GET - Users list
* `../api/users/<username>`  - GET PUT DELETE - Users details, //Let me know if you prefer user's id's

* `../api/users/token-refresh/`  - POST 
* `../api/users/token-verify/`  - POST 

* `../api/users/<username>/change-password/` POST  //Max 15 chars //TODO More validation/ 
` "password": '', "password2": ''`

   
### Learning Sessions
* `../api/learn/`  - POST create new session {user: , is_active: , test: }
* `../api/learn/`  - GET logged user learning sessions
* `../api/learn/<id>` - GET - spec info
* `../api/learn/<id>/statistics/` - GET specific learnig sessions questions with replies and attemps






