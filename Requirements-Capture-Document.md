## Requirements overview

### Technology used

* JavaScript
* React
* ExpressJS
* Axios
* NodeJS
* MongoDB
* Atlas
* Heroku

## Requirement Assumptions

### Admin
* Admin should have ability to view user data (Ex password)
* Admin should have ability to delete accounts
* Admin should have ability to modify user data (Picture, name, email, send reset link)
* Default admin account (super), can then assign user roles (admin, user, etc) 
* Admins do not need to favourite resorts 


### Anons
Ability to create account
Should view accounts of other users who have favourited a resort

### Users
Should have all abilities of anonymous users
Users should have the ability to favourite/unfavourite resorts
Be able to modify their own account data (username, password, email, name, picture)
Be able to close their account (GDPR)
Be able opt out of receiving emails 


### App
* Delete closed account data
* Home page
- Map of Three Valleys
- Tiles with Images
- React render different location pages

* Page for each resort
- Description
- Weather (Current and past up to three weeks)
- Show best 6 week window 
- Ability to favourite
- Picture

* Add a new resort
* Sign up / Login / Logout Page

* Send email at 18:00 UTC+0 to account with favourited resort if it has snowed in last 24 hours.
* Avoid duplicate emails if more than one resort has snow - add it to one email.

### Data / API

* Get three years of weather (did it snow?) and store.
  - Update 00:00 UTC+0 most recent day. Delete oldest day
* Get detailed 6 weeks historical data (Temp, UV)
* Check for unique emails
* Password requirement



## Non Functional Requirements

Get data within 1 second 
User serverless infrastructure
Create a PWA
Tailwind CSS



our client is a high-end travel agent
specializing in winter sports for
experienced skiers between 35 and 60.
to increase inbound traffic and build
excitement for those traveling soon snow
core is looking to build a pwa which
will allow users to see:

historical snowfall and receive alerts for new
snowfall on select ski resorts.

the application should work within
browsers and have the ability to be
installed as a pwa on android devices

they've hinted they like the look of
generic tailwind CSS

any users should be able to select a
ski resort within the three valleys area
view historical data and highlight the
best six week window based on the previous three years data.

view account of users who have favourited
each ski resort register account

click a link to view the ski ski resort
map

and see current weather of the ski resort

as a logged in user I should be able to
favourite one of those ski resorts then
receive a email at 6pm every day if
there has been snow that day

reset my password add an account photo

as an admin user I'd like to be able to
see a list of users

within a user I should be able to see
which resort they have favourited
see a total count of all users
see a total count of all favourites


## Point by point statement of requirements



## Use cases


