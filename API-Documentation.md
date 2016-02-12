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

Sample request:
GET /instructors/f/levitin

Returns:
```
{
  "data": [
    {
      "courses": [
        {
          "attributes": [],
          "course_name": "Analysis of Algorithms",
          "department": "CSC",
          "level": "1700"
        }
      ],
      "departments": [
        {
          "code": "CSC",
          "name": "Computer Science"
        }
      ],
      "name": "Anany Levitin",
      "rating": 4.4,
      "traits": []
    },
    {
      "courses": [
        {
          "attributes": [],
          "course_name": "Statistical Theory II",
          "department": "MAT",
          "level": "8401"
        },
        {
          "attributes": [
            "Distance Learning"
          ],
          "course_name": "Stats in Health Care Research",
          "department": "MAT",
          "level": "1250"
        }
      ],
      "departments": [
        {
          "code": "MAT",
          "name": "Mathematics"
        }
      ],
      "name": "Michael L. Levitan",
      "rating": null,
      "traits": []
    },
    {
      "courses": [
        {
          "attributes": [
            "Distance Learning"
          ],
          "course_name": "Greece & Rome Art & Culture",
          "department": "CLA",
          "level": "7301"
        },
        {
          "attributes": [],
          "course_name": "Proseminar",
          "department": "LAT",
          "level": "9850"
        },
        {
          "attributes": [],
          "course_name": "Intermediate Latin II",
          "department": "LAT",
          "level": "1122"
        },
        {
          "attributes": [],
          "course_name": "Independent Study",
          "department": "CLA",
          "level": "3001"
        },
        {
          "attributes": [],
          "course_name": "Latin:  Independent Study",
          "department": "LAT",
          "level": "5900"
        },
        {
          "attributes": [],
          "course_name": "Greek:  Indpendent Study",
          "department": "GRK",
          "level": "5900"
        }
      ],
      "departments": [
        {
          "code": "LAT",
          "name": "Latin"
        },
        {
          "code": "CLA",
          "name": "Classical Studies"
        },
        {
          "code": "GRK",
          "name": "Greek"
        }
      ],
      "name": "Valentina S. DeNardis",
      "rating": null,
      "traits": []
    }
  ],
  "status": "success"
}
```
###GET /courses/f/:search_string

###GET /instructor/:instructor_name
###GET /course/:course_name