# User Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should be symmetrical
* Upon successful account creation, user should be redirected to home page
* When failing to register, the form should be repopulated with user's prior input
* Error messages should also be displayed with failed registration

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should be symmetrical 
* Upon successful login, user should be redirected to home page 
* When login fails, the form should be repopulated with user's valid prior input
* An error message should display when login fails

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

**Acceptance Criteria**
* On login & signup pages, have a "Demo User" button to use site as a normal user

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a login page.

**Acceptance Criteria**
* Logout button should be in the navigation bar & accessible from any page
* Upon logout, redirect to login page

## Haunt Lists

### Create hauntlists
- As a logged in user, I want to be able to post new hauntlists
  - When I'm on the `/new-hauntlist` page:
    - I can write and submit a new hauntlist

**Acceptance Criteria**
* User must be logged in
* Logged in user posts new list to /hauntlists

### View hauntlists
- As a logged in or logged out user, I want to be able to view a selection of the most recent hauntlists.
  - When I'm on the /hauntlists page:
    - I can view the ten most recently posted hauntlists.

**Acceptance Criteria**
* User does not have to be logged in 
* View 10 most recently posted hauntlists

### Updating hauntlists
- As a logged in user, I want to be able to edit my hauntlists by clicking an Edit button associated with the hauntlist on that hauntlist page.
  - When I'm on the /hauntlist/:id, or /users/:id/hauntlist pages:
    - I can click the status to make a change to the haunt's status I have posted.

**Acceptance Criteria**
* User must be logged in
* Need an edit button on hauntlist page
* ?? Need clarification on haunt status

### Deleting hauntlists
- As a logged in user, I want to be able to delete my hauntlists by clicking a Delete button associated with the hauntlist on that haunt's edit page.
  - When I'm on the /hauntlist/:id/edit page:
    - I can click "Delete" to permanently delete a hauntlist I have posted.
    - I do not want to accidentally delete my list 

**Acceptance Criteria**
* need delete button on hauntlists/edit page
* should have a confirmation dialogue to prevent accidental deletion

## Haunt

### View haunt
- As a logged in or logged out user, I want to be able to view a specific haunt and its associated haunt reviews and those haunt review's comments.
  - When I'm on the /haunt/:id page:
    - I can view the content of the haunt, as well as the associated haunt review and haunt review comments.

**Acceptance Criteria**
* Do not need to be logged in
* Should display haunt, its reviews, reviews' comments

### Review Haunt 
As a logged in user, I want to be able to write a review for a haunt using a 5 star rating system and textual feedback. 
  - Should be easy to write a review
  - I want to have the fields I wrote pre-filled out if there was an error 

**Acceptance Criteria**
* Must be logged in
* Review is required
* Must click star that corresponds with rating (ie: 1st star is 1 star, 4th star is 4 stars)
* If there as an error, fields should be pre-filled out with user's input
* Error message should be displayed denoting errors

### Update Review 
As a logged in user, I want to be able to edit the reviews I own by clicking an Edit button associated with the review on the Haunt’s page. 
  - When I go to edit the review, I want my old review pre-filled out so I can edit it easily 
  - I do not want anyone else to be able to edit my review

**Acceptance Criteria**
* Must be logged in
* Fields should be filled out with user's old review information
* User can only edit their own review
* If there as an error, fields should be pre-filled out with user's input
* Error message should be displayed denoting errors

### Delete Review 
As a logged in user, I want to be able to delete the reviews I own by clicking a Delete button associated with the review’s edit option on the Haunt’s page.
  - I do not want others to be able to delete my review
  - I do not want to delete my review by accident 
  - When I’m on the  /haunt/:id, or /users/:id/haunt pages:  

**Acceptance Criteria**
* Must be logged in
* Can only delete your own reviews
* There should be a confirmation for deleting review
