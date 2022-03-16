
---

## Introduction

### Description

This section contains the identified requirements for the SnowCore project. This includes both requirements from the customer, and any assumed or decomposed requirements. Additional detail is provided for requirements, where required, to clarify meaning and scope. 

### Prioritisation
Each requirement has been assigned a priority in accordance with the scale below:

| Pri        | Description |
| :----:     | :---        |
| H    | Requirement is mandatory for system functionality.  |
| M    | Requirement is important for system functionality, and without it the system will be degraded, but still functional.  |
| L    | Requirement is desirable; however, it is not necessary for system functionality. A ‘nice-to-have’.  |

---

## Functional Requirements


| ID        | Requirement Text | Priority | Additional Detail |
| :----:    | :---             | :----:   | :---              |
| SC-001    | The application shall support ski resorts within the Three Valleys area. | Pri  | Three Valleys required for minimum viable product, with potential to extend to further resorts |
| SC-002    | Snowfall data shall be scraped or pulled from an API.  | Pri  |  |
| SC-003    | The application shall work within desktop browsers. | Pri  |  |
| SC-004    | Any user shall be able to view the historical snowfall data for a selected ski resort. | Pri  |  |
| SC-005    | A recommended 6-week skiing period for a selected resort will be highlighted to the user based upon 3-years of previous data. | Pri  |  |
| SC-006    | Any user shall be able to click a link to view a piste map for a selected ski resort. | Pri  |  |
| SC-007    | Any user shall be able to view the current weather of a ski resort. | Pri  |  |
| SC-008    | A logged-in user shall be able to favourite a ski resort to receive fresh snow updates.  | Pri  |  |
| SC-009    | Fresh snow alerts shall be emailed to users at 18:00 each day, if there has been fresh snowfall that day.  | Pri  | Where multiple ski resorts experience snow, all snow reports will be compiled into a single email.  |
| SC-010    | A logged-in user shall be able to unfavourite a ski resort.  | Pri  |  |
| SC-011    | A user shall be able to opt-in and opt-out of receiving emails. | Pri  |  |
| SC-012    | Any user shall be able to view a count of users who have favourited a ski resort.  | Pri  |  |
| SC-013    | Any user shall be able to view the accounts of users who have favourited a resort. | Pri  |  |
| SC-014    | A new user shall be able to register an account.  | Pri  |  |
| SC-015    | A logged-in user shall be able to reset their password.  | Pri  |  |
| SC-016    | A logged-in user shall be able to add an account photo.  | Pri  |  |
| SC-017    | A logged-in user shall be able to close their account at any time, removing their data in the process (GDPR). | Pri  | This is in accordance with article 17 of the GDPR - the [Right to Erasure](https://gdpr.eu/right-to-be-forgotten/). |
| SC-018    | The application shall be delivered with a default administrator account.   | Pri  |  |
| SC-019    | An administrator shall be able to view a list of all users.  | Pri  |  |
| SC-020    | An administrator shall be able to view a list of resorts a user has favourited.  | Pri  |  |
| SC-021    | An administrator shall be able to view a total count of users.  | Pri  |  |
| SC-022    | An administrator shall be able to view a total count of favourites.  | Pri  |  |
| SC-023    | An administrator shall be able to delete user accounts. | Pri  |  |
| SC-024    | An administrator shall be able to assign user roles.  | Pri  | ‘User’, ‘Administrator’.  |
| SC-025    | An administrator shall be able to modify user data, including image, name, and email. | Pri  |  |


---

## Non-Functional Requirements


| ID        | Requirement Text | Priority | Additional Detail |
| :----:    | :---             | :----:   | :---              |
| SC-026    | The application will have the ability to be installed as a PWA on Android devices. | Pri  |  |
| SC-027    | The application should incorporate Tailwind CSS.  | Pri  |  |
| SC-028    | The application should use a serverless infrastructure.  | Pri  |  |
| SC-029    | Password security measures will be used… | Pri  |  |
| SC-030    | Duplicate email sign-ups disallowed… | Pri  |  |
| SC-031    | Data must be timely (within 1 second) | Pri  |  |

---


<hr width="35%">

## Requirement Assumptions
This section contains identified requirements for this project. This includes both requirements  
from the customer, and any assumed requirements.

### Application users

#### Admins
A default admin account (super) can assign user roles (admin, user, etc).

All admins should have the abilities to:
* View user data (Excluding password);
* Modify user data (picture, name, email, send reset link);
* Delete user accounts.

Admins do not need user capabilities such as adding a resort to favourites.

#### Anons
An anon is a user who is not signed in to an account.

They should have the ability to:
* Create an account;
* View accounts of other users who have favourited a resort.

#### Users
A user needs the following abilities:
* View accounts of other users who have favourited a resort;
* Favourite/unfavourite resorts;
* Modify their account data (username, password, email, name, picture);
* Close their account, removing their data in the process (GDPR);
* Opt-in and out of receiving emails. 

<hr width="35%">

### App
Requirements relevant to the application function are given in this section.

#### Deleting data pertaining to closed accounts
A user should be able to close their account at any time, permanently removing their data from any databases.   
This is in accordance with article 17 of the GDPR - the [Right to Erasure](https://gdpr.eu/right-to-be-forgotten/).

#### Pages
Implementations of a home page could include:
- a map of Three Valleys, or;
- Tiles containing Images of the resorts.

The application could be built using React to render a different page for each resort. These pages may include:
- A Description;
- Weather (both current and up to three weeks of prior data);
- A best 6-week window, determined empirically;
- An option to add as a favourite;
- Picture(s).

Supplementary application pages include "Sign Up", "Login", and" Log out" pages.

#### Other app-specific requirements
The customer also identified the potential need to add new resorts to the application.  
The application should send an email at 18:00 UTC+0 to a user account with a favourited resort if it has snowed in the last 24 hours.  
We should avoid duplicate emails if more than one resort has snow; compiling daily information into one email.  
The application should check for duplicate emails on sign up, and require a secure password.

<hr width="35%">

### Data / API
To make an accurate assessment of the best 6-week window we require three years of historical data for each resort.  
We must first derive what constitutes good skiing weather, but [The Snow Center](https://www.thesnowcentre.com/snowsure/news/what-are-the-perfect-snow-conditions-for-skiing-and-snowboarding) suggests that   
this can simply be determined by snowfall. If this is the case the data can be superficial to reduce size.   
A dataset of this information might simply include day and snowfall, where snowfall is a dichotomous value.

|Day |Snow |
|---|---|
|300|0|
|299|1|
|298|1|
|...|...|


This data should update daily, preferably at 00:00 UTC+0. The last day of data can be removed with each data update.  
The customer identified the requirement that the most recent 6 weeks of data must be detailed, including all the  
relevant information available from the API.

<hr width="35%">

### Technology
The following technologies as possible tools to use:
* JavaScript
* React
* ExpressJS
* Axios
* NodeJS
* MongoDB
* Atlas
* Heroku

## Non Functional Requirements
The customer identified the following non-functional application requirements:
* The application must be available as a PWA;
* The application should have the look of [Tailwind CSS](https://tailwindcss.com/).

We have recognised further non-functional application requirements:
* Data must be timely (within 1 second);
* The application should use a serverless infrastructure.

<hr width="35%">

## Customer Brief

> our client is a high-end travel agent  
> specializing in winter sports   
> for experienced skiers between 35 and 60.   

To increase inbound traffic and build excitement for those travelling soon SnowCore  
is looking to build a PWA which will allow users to see:
* Historical snowfall and;
* Receive alerts for new snowfall on select ski resorts.

the application should:
* Work within browsers;
* Have the ability to be installed as a PWA on android devices.

> they've hinted they like the look of generic tailwind CSS.

_**Any users**_ should be able to:
* select a ski resort within the three valleys area,
   * view historical data,   
   and highlight the best six-week window based on the previous three years data;
* view account of users who have favourited each ski resort;
* register an account;
* click a link to view the ski resort map;
* and see current weather of the ski resort.

_**As a logged in user**_ I should be able to:
* favourite one of those ski resorts,
   * then receive an email at 6 pm every day  
   if there has been snow that day;
* reset my password;
* add an account photo;

_**As an admin user**_ I'd like to be able to:
* see a list of users;
* Within a user I should be able to see
   * which resort they have favourited;
* see a total count of all users;
* see a total count of all favourites.

<hr width="35%">

## Point by point statement of requirements

<hr width="35%">

## Use cases
Following the requirements gathering, the use cases are defined for each user.
### Admin
| Use Case| Description | Actors | Assumptions | Steps | 
| --- | --- | --- | --- | --- |
| View User Data | The admin user accesses a user’s page to view their account data. | Admin | None |  1. The Admin logs in. <br /> 2. Admin navigates to the user's profile. <br /> 3. The user data is viewed.  |
| Modify User Data | The admin user modifies a user’s data. | Admin | None |  1. The Admin logs in. <br /> 2. Admin navigates to the user's profile. <br /> 3. The user’s data is modified. <br /> 4. Confirm the changes. |
| Delete User | The admin user deletes a user’s account. | Admin | None |  1. The Admin logs in. <br /> 2. Admin navigates to the user's profile. <br /> 3. The account is selected for deletion. <br /> 4. Confirm the changes.  |

![Admin Use Case Diagram](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/admin_use_case.png?raw=true)

### User
| Use Case| Description | Actors | Assumptions | Steps | 
| --- | --- | --- | --- | --- |
| View Another Account | The user accesses another user’s page who has favourited a resort. | User | Resorts have been favourited |  1. The User Logs in. <br /> 2. The user navigates to the list of resorts. <br /> 3. The user selects a resort. <br /> 4. The user selects another user that has favourited the resort.  |
| Favourite or Unfavourite | The user favourites or unfavourites resorts. | User | None |  1. The User logs in. <br /> 2. The user navigates to the list of resorts. <br /> 3. The user selects a resort.  <br /> 4. The user favourites or unfavourites the resort. |
| Modify Account | The user modifies their account data. | User | None |  1. The User Logs in. <br /> 2. The user navigates to their profile. <br /> 3. The account is data is modified. <br /> 4. Confirm the changes.  |
| Close Account | The user removes their account. | User | None |  1. The User Logs in. <br /> 2. The user navigates to their profile. <br /> 3. The account is selected for deletion. <br /> 4. Confirm the changes.  |
| Email Reminders | The user opt-in or opt-out of receiving email reminders. | User | None |  1. The User Logs in. <br /> 2. The user navigates to their profile. <br /> 3. The account updates the email reminder control. <br /> 4. Confirm the changes.  |

![UserUse Case Diagram](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/user_use_case.png?raw=true)

### Anon
| Use Case| Description | Actors | Assumptions | Steps | 
| --- | --- | --- | --- | --- |
| Create Account | A new account is created. | Anon | None |  1. Anon navigates to “Create User”. <br /> 2. Anon enters their account details. <br /> 3. Confirm the changes.  |
| View Another Account | Anon accesses another user’s page who has favourited a resort. | User | Resorts have been favourited |  1. Anon navigates to the list of resorts. <br /> 2. Anon selects a resort. <br /> 3. Anon selects another user that has favourited the resort.  |

![Anon Use Case Diagram](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/anon_use_case.png?raw=true)

