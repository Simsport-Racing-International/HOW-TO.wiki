# Race Setup
This page provides all action items for pre- and post race.

## Pre Race
- When the previous race has ended, configure a practice server for the next race (manual for the time being)
- Setup the race server.
  - For ACC this is done in accweb
  - For LMU this is done in the Simgrid
- For ACC get a new BOP file using `/bopfile <trackname>`. If there is a lot of time between initial setup and the race, check ±5 days in advance whether the BOP has updated.
- Pay attention to:
  - The server format should be: SSRI - S01R01 - TrackName - Unique Championship Name (- Tier X optional) - Race (X optional)
  - The practice server should be in the same format, except ` - Race` should be ` - Practice`.
  - For subsequent events check the server name
     - Update the race identifier (e.g., R01 to R02)
     - Update the track name
  - Always check:
     - The weather: should be in line with communication
     - The session overtime: should be 2x the 107% laptime
     - For endurance events: driver count, stint time, max total drivertime
- Write a template message (see below) in the bulletin board > 3 days before the race

``` Template TODO```

## Post Race
- For ACC use `/get-resulst <accweb-server-id>` discord command to retrieve a quali and raceresult json and upload these to the simgrid
- Wait for the stewards to dish out potential penalties (see the steward channel or notice board)
- Apply the penalties in simgrid
- Apply the penalties in the leaderboard acp by going to the index, selecting your championship and hitting 'apply penalties'.
  - Important: each driver can only get 1 penalty for now. So you need to accumulate them in advance if 1 driver has multiple penalties
- Publish the raceresult in the simgrid
- Optionally write a result post as per the template below

``` Tempalte TODO```
