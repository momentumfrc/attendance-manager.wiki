# /users/
## Methods
| Method | URL | Description | Required Role |
| --- | --- | --- | --- |
| POST | /users/ | Create a new user | **Mentor** |
| GET | /users/id/{id} | Get user with id | None |
| GET | /users/search?name={name} | Get users with names starting with {name} (case insensitive) | None |
| GET | /users/all | Get all users | None |
| PUT | /users/{id} | Update user with id | **Mentor** |

## Schema
```
{
  "id": 1,
  "name": "Jordan Powers",
  "role": "student"|"mentor"|"tool",
}
```

# /events/
## Methods
| Method | URL | Description | Required Role |
| --- | --- | --- | --- |
| POST | /events/ | Register a new event | **Mentor** \| **Tool** |
| GET | /events/date/{year}/{month}/{day} | Get all events on specified day | None |
| GET | /events/subject/{id} | Get all events with specified subject id | None |
| GET | /events/registrar/{id} | Get all events with specified registrar id | None |
| PUT | /events/{id} | Update event with id | **Mentor** |

## Schema
```
{
  "id": 1,
  "subjectId": 2,
  "type": "in"|"out",
  "registrarId": 1,
  "date": "@1596403190",
  "notes": ""
}
```

