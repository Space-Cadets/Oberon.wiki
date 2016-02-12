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

###GET /instructors/f/:search_string
###GET /courses/f/:search_string

###GET /instructor/:instructor_name
###GET /course/:course_name