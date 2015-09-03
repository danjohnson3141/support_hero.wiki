# Hero Preferences Routes
### GET /hero_preferences
Index - Returns all **Hero Preferences** sorted by date.
###### Curl Command
```
curl -X GET 'http://localhost:3000/hero_preferences'
```
###### JSON
```
{
  "hero_preferences": [
    {
      "id": 1
      "scheduled_on": "2015-11-01",
      "hero": {
        "id": 3,
        "first_name": "Vicente",
        "last_name": "Fox",
        "title": "Support Hero Manager",
        "bio": "Vicente Fox Quesada is a Mexican businessman who was President of Mexico from 1 December 2000, to 30 November 2006 under the National Action Party."
      }
      "can_schedule": true,
      "notes": "I will be camping on this day."
    },
  ...
 ]
}
```
***
### GET /hero_preferences/:id
Show - Returns single **Hero Preference** matching :id param.
###### Curl Command
```
curl -X GET 'http://localhost:3000/hero_preferences/5'
```
###### JSON
```
{
  "hero_preference": 
    {
      "id": 1
      "scheduled_on": "2015-11-01",
      "hero": {
        "id": 3,
        "first_name": "Vicente",
        "last_name": "Fox",
        "title": "Support Hero Manager",
        "bio": "Vicente Fox Quesada is a Mexican businessman who was President of Mexico from 1 December 2000, to 30 November 2006 under the National Action Party."
      }
      "can_schedule": true,
      "notes": "I will be camping on this day."
    }
}
```
***
### GET /hero_preferences/hero/:id
Show - Returns all **Hero Preferences** for the hero id passed in.
###### Curl Command
```
curl -X GET 'http://localhost:3000/hero_preferences/hero/3'
```
###### JSON
```
{
  "hero_preferences": [
    {
      "id": 1
      "scheduled_on": "2015-11-01",
      "can_schedule": true,
      "notes": "I will be camping on this day."
    },
    {
      "id": 3,
      "scheduled_on": "2015-09-21",
      "can_schedule": true,
      "notes": "Molestiae quod aut voluptas velit quia consectetur temporibus. Quae consequatur minus sit tenetur quis ut suscipit. Aut et laboriosam."
    },
  ]
}
```
***
### POST /hero_preferences
Create - Create a new **Hero Preference** using passed in post data. Will return a 201 as well as JSON showing the newly create Support Hero.
###### Curl Command
```
curl -X POST -H "Content-Type: application/json" -d '{
  "hero_preference": {
    "scheduled_on": "2015-12-18",
    "hero_id": 2,
    "can_schedule": false,
    "notes": "Please do not schedule me this day."
  }
}' 'http://localhost:3001/hero_preferences'
```
###### JSON
```
{
  "hero_preference": {
    "id": 11,
    "scheduled_on": null,
    "can_schedule": false,
    "notes": "Please do not schedule me this day.",
    "hero": {
      "id": 2,
      "first_name": "Boris",
      "last_name": "Karloff",
      "title": "Support Hero II",
      "bio": "Boris Karloff was an English-born actor who played the monster in Frankenstein and became synonymous with horror films of the 1930s."
    }
  }
}
```
***
### PUT/PATCH /hero_preferences/:id
Update - Update an existing **Hero Preference's** information using the passed in post data. Will return a 204 on success. No JSON is returned.
###### Curl Command
```
curl -X PUT -H "Content-Type: application/json" -d '{
  "hero_preference": {
    "can_schedule": true,
    "notes": "Never mind, I can work after all."
  }
}' 'http://localhost:3001/hero_preferences/11'
```
***
### DELETE /hero_preferences/:id
Destroy - Delete the **Hero Preference** matching the :id param.
###### Curl Command
```
curl -X DELETE 'http://localhost:3000/hero_preferences/15'
```