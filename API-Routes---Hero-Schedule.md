# Hero Schedules Routes
### GET /hero_schedules
Index - Returns all **Hero Schedules** sorted by date. Can be called with optional `start_date` and/or `end_date`  to limit results. Example: `GET /hero_schedules?start_date=yyyy-mm-dd&end_date=yyyy-mm-dd`. Schedules include holidays and weekends if applicable. Includes hero assigned.
```
json
```
***
### GET /hero_schedules/:id
Show - Returns single **Hero Schedule** matching :id param. Includes scheduled days. 
With `GET /hero_schedules/today` this route will return today's Support Hero only.
```
json
```
***
### POST /hero_schedules
```
Post Data
{ hero: 
  { first_name: "New", 
    last_name: "Guy", 
    title: "Intern", 
    bio: "A little green."
  }
}
```
Create - Create a new **Hero Schedule** using passed in post data. The only required field is `first_name`. Will return a 201 as well as JSON showing the newly create Support Hero.
***
### PUT/PATCH /hero_schedules/:id
```
json
```
Update - Update an existing **Hero Schedule** information using the passed in post data. Will return a 204 on success. No JSON is returned.
***
### DELETE /hero_schedules/:id
Destroy - Delete the **Hero Schedule** matching the :id param. Will also delete all associated `hero_schedule` records (use with caution). Returns 200.