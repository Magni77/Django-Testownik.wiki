## API




Documentation available at `../api/docs/`

+

### TESTS
* `../api/tests/`  - List of tests- GET
* `../api/tests/<ID>` - Test details/delete/edit - GET, PUT, DELETE
* `../api/tests/<ID>/questions/` - List of questions - GET, POST
* `../api/tests/<ID>/questions/<ID>/` - Detail of specific question - GET, PUT, DELETE
* `../api/tests/<ID>/questions/<ID>/answers/`  List of answers - GET, POST
* `../api/tests/<ID>/questions/<ID>/answers/<ID>`  -  Detail of specific answer - GET, PUT, DELETE
``
* `../api/tests/<ID>/comments` - GET, POST
Example GET:
>`
    {
        "content": "Super test!",
        "date": "2017-04-02T16:35:30.380445Z",
        "user": "TestUser"
    },`
Example POST  `{
    "content": "",
    "user": nul  }`

* `../api/tests/<ID>/mark` - GET, POST
* `../api/tests/<ID>/mark/average` - GET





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
* `../api/learn/<id>/statistics/<id>` - GET specific question statistics
* `../api/learn/<id>/statistics/<id>/correct|wrong` - GET adds correct_answers += 1 | wrong_answers += 1


