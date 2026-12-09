# Smart Scheduling of Electric Vehicles

## COMP2002/G52 GRP: Software Engineering Group Project

### Team 9

The root directory for team 9's group project on the smart scheduling of electric vehicles.

#### Project Brief

*When everybody transitions from Petrol and Diesel cars to EV, will the grid be able to cope?*

*In winter 2019, an Atos colleague took a holiday in Norway. Driving to a ski resort near Oslo on a Friday evening, he discovered that the popularity of Electric Vehicles and abundance of charging points resulted in the electricity distribution system being unable to meet the peak requirement for demand.*

***Will the successful implementation of government policy to get petrol and diesel cars off the road by 2035 make it impossible for the national grid to cope? Or is there a smarter way to schedule the charging of electric vehicles to maximise the use of renewable electricity at times of peak supply?***

#### Team Members
- Apollon Nakopoulos ([psyan7](mailto:psyan7@nottingham.ac.uk))
- Dan Carlo Sioson ([psyds9](mailto:psyds9@nottingham.ac.uk))
- Daniel Farquhar ([psydf2](mailto:psydf2@nottingham.ac.uk))
- Danylo Szlachetko Blackburn ([psyds10](mailto:psyds10@nottingham.ac.uk))
- Giovanni Besla ([psygb2](mailto:psygb2@nottingham.ac.uk))
- Zain Rashid ([psyzr2](mailto:psyzr2@nottingham.ac.uk))

### Project Supervisor
Dr Geert De Maere ([pszgd](geert.demaere@nottingham.ac.uk))

#### Industry Sponsors Contact
Andy Wallace, Atos Head of Innovation (<Andrew.wallace@atos.net>)

Mike Smith, Atos Chief Technology Officer (<Mike.smith@atos.net>)

## Configuration

Credentials are read from environment variables rather than stored in the code:

| Variable | Used for |
|---|---|
| `DJANGO_SECRET_KEY` | Django secret key |
| `DB_HOST`, `DB_PASSWORD` | MySQL database (web app and simulation scripts) |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | SMTP account for password-reset emails |

For the maps on the user pages, replace `YOUR_GOOGLE_MAPS_API_KEY` in `djangoProject/templates/userHome.html` and `userScheduled.html` with your own Google Maps JavaScript API key.
