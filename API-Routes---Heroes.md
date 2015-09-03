# Heroes Routes
### GET /heroes
Index - Returns all **Support Heroes** sorted by last_name, first_name. Includes scheduled days. Schedules include holidays and weekends if applicable.
###### Curl Command
```
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/heroes'
```
###### JSON
```
{
 "heroes": [
   {
     "id": 10,
     "first_name": "Luis",
     "last_name": "CK",
     "title": "Support Hero I",
     "bio": "Support team comic relief.",
     "hero_schedules": [
      {
        "id": 27,
        "scheduled_on": "2015-09-22",
        "weekend": true,
      },
      {
        "id": 63,
        "scheduled_on": "2015-09-28",
        "weekend": false,
      }
   ]
  },
  ...
 ]
}
```
***
### GET /heroes/:id or GET /heroes/today
Show - Returns single **Support Hero** matching :id param. Includes scheduled days. 
With `GET /heroes/today` this route will return today's Support Hero only.
###### Curl Command
```
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/heroes/4'
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/heroes/today'
```
###### JSON
```
{
  "hero": {
    "id": 4,
    "first_name": "Matte",
    "last_name": "Smith",
    "title": "Time Lord",
    "bio": "Also known as \"The Doctor\". Enjoys traveling in space and time.",
    "hero_schedules": [
      {
        "id": 4,
        "scheduled_on": "2015-09-07",
        "weekend": false,,
            "holiday": {
                "name": "Labor Day",
                "description": "Have a great day off! You've earned it"
            },
      },
      {
        "id": 12,
        "scheduled_on": "2015-09-13",
        "weekend": false,
      },
      {
        "id": 20,
        "scheduled_on": "2015-09-22",
        "weekend": true,
      },
      {
        "id": 67,
        "scheduled_on": "2015-10-02",
        "weekend": false,
      }
    ]
  }
}
```
***
### POST /heroes
Create - Create a new **Support Hero** using passed in post data. The only required field is `first_name`. Will return a 201 as well as JSON showing the newly create Support Hero.
###### Curl Command
```
curl -X POST -H "Content-Type: application/json" -d '{ "hero": 
  { "first_name": "Johnny", 
    "last_name": "New Guy", 
    "title": "Intern", 
    "bio": "The newest person on the team."
  }
}' 'https://polar-cliffs-1747.herokuapp.com/heroes'
```
###### JSON
```
{
  "hero": {
    "id": 15,
    "first_name": "Johnny",
    "last_name": "New Guy",
    "title": "Intern",
    "bio": "The newest person on the team."
  }
}
```
***
### PUT/PATCH /heroes/:id
Update - Update an existing **Support Hero's** information using the passed in post data. Will return a 204 on success. No JSON is returned.
###### Curl Command
```
curl -X PUT -H "Content-Type: application/json" -d '{ "hero": 
  { "first_name": "Johnny", 
    "last_name": "New Guy", 
    "title": "Intern Level 2", 
    "bio": "No longer the newest person on the team."
  }
}' 'https://polar-cliffs-1747.herokuapp.com/heroes/15'
```
***
### DELETE /heroes/:id
Destroy - Delete the **Support Hero** matching the :id param. Will also delete all associated `hero_schedule` records (use with caution). Returns 200.
###### Curl Command
```
curl -X DELETE 'https://polar-cliffs-1747.herokuapp.com/heroes/15'
```