# Hero Schedules Routes
### GET /hero_schedules
Index - Returns all **Hero Schedules** sorted by date. Schedules include holidays and weekends if applicable. Includes hero assigned.

Options:
* `GET /hero_schedules?start_date=yyyy-mm-dd&end_date=yyyy-mm-dd`
* `GET /hero_schedules/current/:unit_of_time`. unit_of_time values: `week` | `month` | `year`

###### Curl Command
```
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/hero_schedules'
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/hero_schedules/current/month'
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/hero_schedules/current/year'
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/hero_schedules?start_date=2015-10-01&end_date=2015-10-14
```
###### JSON
```
{
  "hero_schedules": [
    {
      "id": 3,
      "scheduled_on": "2015-09-04",
      "holiday": null,
      "weekend": false,
      "hero": {
        "id": 3,
        "first_name": "Vicente",
        "last_name": "Fox",
        "title": "Suport Hero Manager",
        "bio": "Vicente Fox Quesada is a Mexican businessman who was President of Mexico from 1 December 2000, to 30 November 2006 under the National Action Party."
      }
    },
    {
      "id": 4,
      "scheduled_on": "2015-09-05",
      "holiday": null,
      "weekend": true,
      "hero": {
        "id": 4,
        "first_name": "Matte",
        "last_name": "Smith",
        "title": "Time Lord",
        "bio": "Also known as \"The Doctor\". He enjoys traveling in space and time as well. "
      }
    },
    ...
   ]
}
```
***
### GET /hero_schedules/:id
Show - Returns single **Hero Schedule** matching :id param. Includes scheduled days. 
With `GET /hero_schedules/today` this route will return today's Support Hero only.
###### Curl Command
```
curl -X GET 'https://polar-cliffs-1747.herokuapp.com/hero_schedules/1'
```
###### JSON
```
{
  "hero_schedule": {
    "id": 1,
    "scheduled_on": "2015-09-02",
    "holiday": null,
    "weekend": false,
    "hero": {
      "id": 1,
      "first_name": "Sherry",
      "last_name": "Turkle",
      "title": "Suport Hero III",
      "bio": "Currently the Abby Rockefeller Mauzé Professor of the Social Studies of Science and Technology at the Massachusetts Institute of Technology."
    }
  }
}
```
***
### POST /hero_schedules
Create - Create a new **Hero Schedule** using passed in post data. The only required field is `first_name`. Will return a 201 as well as JSON showing the newly create Support Hero.
###### Curl Command
```
curl -X POST -H "Content-Type: application/json" -d '{
  "hero_schedule": {
    "scheduled_on": "2015-10-12",
    "hero_id": 1
  }
}' 'https://polar-cliffs-1747.herokuapp.com/hero_schedules'
```
###### JSON
```
{
  "hero_schedule": {
    "id": 41,
    "scheduled_on": "2015-10-12",
    "holiday": {
      "name": "Columbus Day",
      "description": "Hmmm...."
    },
    "weekend": false,
    "hero": {
      "id": 1,
      "first_name": "Sherry",
      "last_name": "Turkle",
      "title": "Support Hero III",
      "bio": "Currently the Abby Rockefeller Mauzé Professor of the Social Studies of Science and Technology at the Massachusetts Institute of Technology."
    }
  }
}
```
***
### PUT/PATCH /hero_schedules/:id
Update - Update an existing **Hero Schedule** information using the passed in post data. Will return a 204 on success. No JSON is returned.
###### Curl Command
```
curl -X POST -H "Content-Type: application/json" -d '{
  "hero_schedule": {
    "scheduled_on": "2015-10-12",
    "hero_id": 2
  }
}' 'https://polar-cliffs-1747.herokuapp.com/hero_schedules/41'
```
***
### DELETE /hero_schedules/:id
Destroy - Delete the **Hero Schedule** matching the :id param. Returns 200/404.
###### Curl Command
```
curl -X DELETE 'https://polar-cliffs-1747.herokuapp.com/hero_schedules/41'
```