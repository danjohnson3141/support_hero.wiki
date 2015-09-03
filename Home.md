Welcome to the Support Hero wiki!

Below are the challenge requirements and how my solution would address them.

######1. Display today’s Support Hero. (Display the "on-call" support person).
> For this, the front-end applications would call `GET heroes/today` which is a dual purpose show route. In place of `today` you can, instead, pass a hero id.

######2. Display a single user’s schedule showing the days they are assigned to be Support Hero.
> This is accomplished using the `GET heroes/:id` route. The hero's schedule is included in the serialized JSON (see the [heroes API wiki](https://github.com/danjohnson3141/support_hero/wiki/API-Routes---Heroes) for more information.

######3. Display the full schedule for all users in the current month.
> Schedules for the current month can be retrieved using `GET hero_schedules/current/month`. `week`, `month`, and `year` are supported. There is also an alternate syntax to ask for schedules by date range. See the [hero_schedules API wiki](https://github.com/danjohnson3141/support_hero/wiki/API-Routes---Hero-Schedule) for more information.

######4. Users should be able to mark one of their days on duty as undoable
> Users can mark days they do not wish to work using the [hero preferences](https://github.com/danjohnson3141/support_hero/wiki/API-Routes-Hero-Preferences) API. 

######4a. The system should reschedule accordingly
> When a user marks a day they cannot work the system will remove them from that day and assign the replacement support hero. If no replacement hero is supplied the system will pick on at random.

######4b. Should take into account weekends and California’s holidays.
> A weekend boolean is included with each hero_schedule JSON object giving the front-end applications the ability to display/react accordingly. Holidays are managed via the [holidays API](https://github.com/danjohnson3141/support_hero/wiki/API-Routes---Holidays). Each hero_schedule JSON object has a holiday element that will be populated if the schedule falls on a holiday. 

######5. Users should be able to swap duty with another user’s specific day
> Use `PUT heroes_schedule/:id` to make changes to a hero schedule. See the [hero_schedules API wiki](https://github.com/danjohnson3141/support_hero/wiki/API-Routes---Hero-Schedule) for more information.

##Conclusion
If this were an actual project, where back-and-forth dialog with the business stakeholders was possible, I would have suggested doing some things differently. As it is, I made an effort to work within the project constraints and try to demonstrate one way I might approach a challenge such as this. Thank you for taking the time to review my code challenge. - Dan Johnson