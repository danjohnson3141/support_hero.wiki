# Holidays Routes
### GET /holidays
Index - Returns all **Holidays** sorted by date.
###### Curl Command
```
curl -X GET 'http://localhost:3000/holidays'
```
###### JSON
```
{
  "holidays": [
    {
      "holiday_date": "2015-01-01",
      "name": "New Years Day",
      "description": "I will never drink again!"
    },
    {
      "holiday_date": "2015-01-19",
      "name": "Martin Luther King",
      "description": ""
    },
  ...
 ]
}
```
***
### GET /holidays/:id or GET /holidays/year/yyyy
Show - Returns single **Holiday** matching :id param.
###### Curl Command
```
curl -X GET 'http://localhost:3000/holidays/5'
```
###### JSON
```
{
  "holiday": {
    "id": 5,
    "holiday_date": "2015-07-03",
    "name": "Independence Day (observed)",
    "description": "Don't loose any fingers"
  }
}
```
***
### POST /holidays
Create - Create a new **Holiday** using passed in post data. Will return a 201 as well as JSON showing the newly create Support Hero.
###### Curl Command
```
curl -X POST -H "Content-Type: application/json" -d '{
  "holiday": {
    "holiday_date": "2015-12-18",
    "name": "Star Wars: The Force Awakens Release Date",
    "description": "Everyone take the day off and go see Star Wars!!!"
  }
}' 'http://localhost:3001/holidays'
```
###### JSON
```
{
  "holiday": {
    "id": 12,
    "holiday_date": "2015-12-18",
    "name": "Star Wars: The Force Awakens Release Date",
    "description": "Everyone take the day off and go see Star Wars!!!"
  }
}
```
***
### PUT/PATCH /holidays/:id
Update - Update an existing **Holiday's** information using the passed in post data. Will return a 204 on success. No JSON is returned.
###### Curl Command
```
curl -X PUT -H "Content-Type: application/json" -d '{
  "holiday": {
    "description": "Take the day off and go see Star Wars! Do not forget popcorn."
  }
}' 'http://localhost:3001/holidays/12'
```
***
### DELETE /holidays/:id
Destroy - Delete the **Support Hero** matching the :id param. Will also delete all associated `hero_schedule` records (use with caution). Returns 200.
###### Curl Command
```
curl -X DELETE 'http://localhost:3000/holidays/15'
```