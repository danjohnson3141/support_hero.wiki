# Heroes Routes

### GET /heroes
Index - Returns all Heroes sorted by last_name, first_name. Includes scheduled days. Schedules include holidays if applicable.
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
### GET /heroes/:id or GET /heroes/today
Show - Returns single Hero matching id param passed. Includes scheduled days. With `GET /heroes/today` this route will return today's Support Hero only.
```
{
  "hero": {
    "id": 4,
    "first_name": "Matte",
    "last_name": "Smith",
    "title": "Time Lord",
    "bio": "Also known as \"The Doctor\". He enjoys traveling in space and time.",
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