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

Sample request:
GET /courses/f/algorithms

```
{
  "data": [
    {
      "attributes": [],
      "course_name": "Algorithms & Data Struc I",
      "department": "CSC",
      "level": "1051",
      "match": 90
    },
    {
      "attributes": [],
      "course_name": "Algorithms & Data Struc II",
      "department": "CSC",
      "level": "1052",
      "match": 90
    },
    {
      "attributes": [],
      "course_name": "Analysis of Algorithms",
      "department": "CSC",
      "level": "1700",
      "match": 90
    }
  ],
  "status": "success"
}
```

###GET /instructor/:instructor_name

Takes the name (exact) of a single instructor, and returns their info
Sample Request:

GET /instructor/Anany Levitin

Returns:
```
{
  "data": {
    "courses": [
      {
        "attributes": [],
        "course_name": "Design and Ana of Algs",
        "department": "CSC",
        "level": "8301"
      },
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
    "reviews": [
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.278150",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test1@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "This class is awesome you should definitely take it"
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.289646",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.294603",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test2@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.300512",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test3@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.306325",
        "inst_rating": 2,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem Ipsum"
      }
    ],
    "traits": []
  },
  "status": "success"
}
```

###GET /course/:course_name
Takes a a single name of a course and returns its info
Sample Request:
GET /courses/Analysis of Algorithms

Returns:
```
{
  "data": {
    "instructors": [
      {
        "courses": [
          {
            "attributes": [],
            "course_name": "Design and Ana of Algs",
            "department": "CSC",
            "level": "8301"
          },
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
      }
    ],
    "name": "Analysis of Algorithms",
    "reviews": [
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.278150",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test1@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "This class is awesome you should definitely take it"
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.289646",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.294603",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test2@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.300512",
        "inst_rating": 5,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test3@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      },
      {
        "class_rating": 5,
        "course": "Analysis of Algorithms",
        "date_created": "2016-02-07T17:08:50.306325",
        "inst_rating": 2,
        "instructor_name": "Anany Levitin",
        "section_crn": 32978,
        "student": "test@villanova.edu",
        "subject": "CSC",
        "subject_level": "1700",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
      }
    ],
    "subject": "CSC",
    "subject_level": "1700",
    "traits": []
  },
  "status": "success"
}
```

### POST /reviews
Takes an object with relevant review data and returns a review

POST /reviews
```
{
    'student': 'test1@villanova.edu',
    'course': 'Analysis of Algorithms',
    'section': 32978,
    'traits': [2, 7, 9, 10]
    'classRating': 5,
    'instRating': 5,
    'reviewBody': "This class is awesome you should definitely take it",
}
```

Response:
```
{
    'status': 'success',
    'message': 'Review Successfully Added'
}
```

### GET /reviews/student/:student_email
Takes a single student email and returns a list of the reviews they have written
Sample request:

GET /reviews/student/test1@villanova.edu

Returns:
```
{
  "reviews": [
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.278150",
      "inst_rating": 5,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test1@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "This class is awesome you should definitely take it"
    }
  ]
}
```

### GET /reviews/:id
Gets a single review given it's id

Sample request:
GET /reviews/1

Response:
```
{
  "data": {
    "class_rating": 5,
    "course": "Analysis of Algorithms",
    "date_created": "2016-02-07T17:08:50.278150",
    "inst_rating": 5,
    "instructor_name": "Anany Levitin",
    "section_crn": 32978,
    "student": "test1@villanova.edu",
    "subject": "CSC",
    "subject_level": "1700",
    "text": "This class is awesome you should definitely take it"
  },
  "status": "success"
}
```

### GET /recent
Returns a list of the 5 most recent reviews, sorted by reverse chronological order (most recent first)

Sample Request:
GET /recent

Response:
```
{
  "data": [
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.306325",
      "inst_rating": 2,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
    },
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.300512",
      "inst_rating": 5,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test3@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
    },
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.294603",
      "inst_rating": 5,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test2@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
    },
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.289646",
      "inst_rating": 5,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
    },
    {
      "class_rating": 5,
      "course": "Analysis of Algorithms",
      "date_created": "2016-02-07T17:08:50.278150",
      "inst_rating": 5,
      "instructor_name": "Anany Levitin",
      "section_crn": 32978,
      "student": "test1@villanova.edu",
      "subject": "CSC",
      "subject_level": "1700",
      "text": "This class is awesome you should definitely take it"
    }
  ],
  "status": "success"
}
```

