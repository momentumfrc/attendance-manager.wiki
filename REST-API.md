# /students/
## Methods
| Method | URL | Description | Required Role |
| --- | --- | --- | --- |
| POST | /students/ | Create a new student | **Mentor** |
| GET | /students/id/{id} | Get student with id | None |
| GET | /students/search?name={name} | Get students with names starting with {name} (case insensitive) | None |
| GET | /students/all | Get all students | None |
| PUT | /students/{id} | Update students with id | **Mentor** |

## Schema
```
{
  "id": 1,
  "name": "Jordan Powers"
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

