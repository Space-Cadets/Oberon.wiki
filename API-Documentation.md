##Search Endpoints
###POST /auth
Authenticates a user based on email and password

Takes:
```
{
  'username': 'testuser@villanova.edu',
  'password': 'testpass'
}
```

Returns:
```
{
  'access_token': 'jwttokenhere'
}
```


###POST /signup
Creates a user in the database

Takes:
```
{
  'firstName': 'firstname',
  'lastname': 'lastname',
  'email': 'test@villanova.edu',
  'password': 'testpass'
}
```

Returns:
```
{
  'status': 'success',
  'message': 'User successfully created'
}
```

###GET /instructors/f/:search_string
###GET /courses/f/:search_string

###GET /instructor/:instructor_name
###GET /course/:course_name