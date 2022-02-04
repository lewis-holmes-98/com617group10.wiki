## Requirements overview

### Technology used
We have identified the following technologies as possible tools to use:
* JavaScript
* React
* ExpressJS
* Axios
* NodeJS
* MongoDB
* Atlas
* Heroku

## Requirement Assumptions
This section contains all requirements identified, including those from the customer and assumptions we have made.
### Admins
A default admin account (super) can assign user roles (admin, user, etc).

All admins should have the abilities to:
* View user data (Excluding password);
* Modify user data (picture, name, email, send reset link);
* Delete user accounts.

Admins do not need user capabilities like adding a favourite resort.

### Anons
An anon is a user who is not signed in to an account.

They should have the ability to:
* Create an account;
* View accounts of other users who have favourited a resort.

### Users
A user needs the following abilities:
* View accounts of other users who have favourited a resort;
* Favourite/unfavourite resorts;
* Modify their own account data (username, password, email, name, picture);
* Close their account, removing their data in the process (GDPR);
* Opt in and out of receiving emails. 


### App
Requirements relevant to the application function are given in this section.
#### Delete closed account data
A user should be able to close their account at any time, permanently removing their data from any databases.   
This is in accordance to article 17 of the GDPR - the [Right to Erasure](https://gdpr.eu/right-to-be-forgotten/).
#### Pages
Implementations of a home page could include:
- a map of Three Valleys, or;
- Tiles containing Images of the resorts.

The application could be built using React to render a different page for each resort. These pages may include:
- A Description;
- Weather (both current and up to three weeks of prior data);
- A best 6 week window, determined empirically;
- An option to add as a favourite;
- Picture(s).

Supplementary application pages include "Sign Up", "Login", and" Log out" pages.

#### Other
The customer also identified the potential need to add new resorts to the application.  
The application should send email at 18:00 UTC+0 to a user account with a favourited resort if it has snowed in last 24 hours.  
We should avoid duplicate emails if more than one resort has snow; compiling daily information into one email.  
The application should check for duplicate emails on sign up, and require a secure password.

### Data / API
To make an accurate assessment of the best 6 week window we require three years of historical data for each resort.  
We must first derive what constitutes good skiing weather, but [The Snow Center](https://www.thesnowcentre.com/snowsure/news/what-are-the-perfect-snow-conditions-for-skiing-and-snowboarding) suggests that this can simply be determined by snowfall. If this is the case the data can be superficial to reduce size. An dataset of this information might simply include day and snowfall, where snowfall is a dichotomous value.

|Day |Snow |
|---|---|
|300|0|
|299|1|
|298|1|
|...|...|


This data should update daily, preferably at 00:00 UTC+0. The last day of data can be removed with each data updates.  
The customer identified the requirement that the most recent 6 weeks of data must be detailed, including all the  
relevant information available from the API.

***

## Non Functional Requirements
We have identified some non-functional application requirements:
* Data must be timely (within 1 second);
* The application should use a serverless infrastructure.

The customer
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


