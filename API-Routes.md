# Heroes Routes

### GET /heroes
Index - Returns all Heroes sorted by last_name, first_name. Includes scheduled days.
```
{
 "heroes": [
   {
     "id": 10,
     "first_name": "Luis",
     "last_name": "CK",
     "title": "Support Hero I",
     "bio": "Support team comic releif.",
     "created_at": "2015-09-01T19:26:29.551Z",
     "updated_at": "2015-09-01T21:18:21.854Z",
     "hero_schedules": [
      {
        "id": 27,
        "scheduled_on": "2015-09-28"
      },
      {
         "id": 63,
         "scheduled_on": "2015-09-28"
      }
  ]
 },
 ...
 ]
}
```
### GET /heroes/:id
Index - Returns single Hero matching id param passed. Includes scheduled days.
```
{
  "hero": {
    "id": 4,
    "first_name": "Matte",
    "last_name": "Smith",
    "title": "Time Lord",
    "bio": "Also known as \"The Doctor\". He enjoys travelling in space and time as well. ",
    "created_at": "2015-09-01T19:26:29.528Z",
    "updated_at": "2015-09-01T21:18:21.835Z",
    "hero_schedules": [
      {
        "id": 4,
        "scheduled_on": "2015-09-04"
      },
      {
        "id": 6,
        "scheduled_on": "2015-09-07"
      },
      {
        "id": 12,
        "scheduled_on": "2015-09-13"
      },
      {
        "id": 20,
        "scheduled_on": "2015-09-21"
      },
      {
        "id": 31,
        "scheduled_on": "2015-10-02"
      },
      {
        "id": 40,
        "scheduled_on": "2015-09-04"
      },
      {
        "id": 42,
        "scheduled_on": "2015-09-07"
      },
      {
        "id": 48,
        "scheduled_on": "2015-09-13"
      },
      {
        "id": 56,
        "scheduled_on": "2015-09-21"
      },
      {
        "id": 67,
        "scheduled_on": "2015-10-02"
      }
    ]
  }
}
```