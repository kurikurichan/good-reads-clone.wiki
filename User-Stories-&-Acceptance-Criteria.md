# User Stories

## Users

### Splash Page
- As a site visitor or a registered user, I want to land on a splash page that shows me exactly what the site is about, and has clear buttons that I can follow to log in or sign up
  - So that I can understand the site's purpose
  - So that I can easily make an account if I want to 
  - So that I can sign in
- As a registered user, I want to see what is new on the site and easily find a log in button
  - So that I can log in 

**Acceptance Criteria**
* Page should be attractive
* Page should clearly show the purpose of the site
* Log in and signup buttons should be easily accessible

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
* Upon successful account creation, user should be redirected to haunts page (showing recent/popular haunts) 
* When failing to register, the form should be repopulated with user's prior input
* Error messages should also be displayed with failed registration

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a login form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the login form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should be symmetrical 
* Upon successful login, user should be redirected to haunts page 
* When login fails, the form should be repopulated with user's valid prior input except for password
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

### User Profile Page (Edit/Delete Profile)
- As a logged-in user (not a demo user), I want to be able to view my profile to view information about my account, see the information tied to my account like my haunt lists, and be able to edit my profile or delete my account from there. 

**Acceptance Criteria**
* Profile should have user's information 
* Profile needs haunt lists 
* Profile should have an edit button
* User should be be able to delete their own account
* Exception is a demo user- they should not be able to delete their account 

## Haunt Lists

### Create hauntlists
- As a logged in user, I want to be able to post new hauntlists
  - When I am viewing all of my hauntlists,
    - I want to be able to create a new hauntlist easily with a single field and add hauntlist button 

**Acceptance Criteria**
* User must be logged in
* Must be at users/:id/hauntlists where it's the same user's id
* Need a field for hauntlist name and a create button, name should be unique
* Clicking button will add the new empty hauntlist to list of hauntlists 

### View hauntlists
- As a logged in or logged out user, I want to be able to view a selection of the most recent hauntlists.
  - When I'm on the /hauntlists page:
    - I can view the ten most recently posted hauntlists.
    - I can view an individual hauntlist by clicking on it (hauntlists/:id)
  - When I am viewing a user's profile (/users/:id/), I can view an individual user's hauntlists on the bottom of their page
    - From a users collection of hauntlists, I can view a specific list by clicking on it

**Acceptance Criteria**
* User does not have to be logged in 
* View 10 most recently posted hauntlists @ /hauntlists
* Can view the hauntlists of a specific user on their profile
* Can view a user's specific hauntlist by clicking on a link to it from their profile/hauntlists page
* Can view an individual hauntlist by clicking on it from the /hauntlists page

### Updating hauntlists
- As a logged in user, I want to be able to edit my hauntlists by clicking an Edit button associated with the hauntlist on that hauntlist page.
  - When I'm on the /hauntlists/:id of a hauntlist I own:
    - I want to be able to change the title of it
    - I want to be able to modify the contents of the hauntlist by adding or removing haunts from it 

**Acceptance Criteria**
* User must be logged in to edit the list 
* Must be their own list
* Need an edit button on hauntlist page
* With edit can make the border of the title show and make the title editable

### Deleting hauntlists
- As a logged in user, I want to be able to delete my hauntlists by clicking a D E L E T E button on that hauntlist's edit page.
  - When I'm on the /hauntlist/:id/edit page:
    - I can click "Delete" to permanently delete a hauntlist I have posted.
    - I should receive a confirmation popup to confirm deletion 
    - no one else should be able to delete my lists 

**Acceptance Criteria**
* need delete button on hauntlists/edit page
* must be that user's thing 
* should have a confirmation dialogue to prevent accidental deletion

## Haunt

### View haunt
- As a logged in or logged out user, I want to be able to view a specific haunt and its associated haunt reviews and those haunt's review's comments.
  - When I'm on the /haunts/:id page:
    - I can view the content of the haunt, as well as the ...associated haunt reviews and those comments therein
    - I should see the haunt's score

**Acceptance Criteria**
* Do not need to be logged in
* Should display haunt, its reviews, score, and reviews' comments

### Review Haunt 
As a logged in user, I want to be able to write a review for a haunt using a 5 star rating system and textual feedback. 
  - Should be easy to write a review
  - I want to have the fields I wrote pre-filled out if there was an error 

**Acceptance Criteria**
* Must be logged in
* Review is required (default is 5 stars)
* Must click star that corresponds with rating (ie: 1st star is 1 star, 4th star is 4 stars)
* If there as an error, fields should be pre-filled out with user's input
* Error message should be displayed denoting errors

### Update Review 
As a logged in user, I want to be able to edit the reviews I own by clicking an Edit button associated with the review on the Haunt’s page. 
  - When I go to edit the review, I want my old review pre-filled out so I can edit it easily 
  - I do not want anyone else to be able to edit my review
  - I cannot edit my review to be empty 
  - I want there to be a submit button to click on to confirm updates

**Acceptance Criteria**
* Must be logged in
* Fields should be filled out with user's old review information
* User can only edit their own review
* If there as an error, fields should be pre-filled out with user's input
* Error message should be displayed denoting errors
* Do not let review field be empty 
* Need submit button 

### Delete Review 
As a logged in user, I want to be able to delete the reviews I own by clicking a Delete button associated with the review’s edit option on the Haunt’s page.
  - I do not want others to be able to delete my review
  - I do not want to delete my review by accident 

**Acceptance Criteria**
* Must be logged in
* Can only delete your own reviews
* There should be a confirmation for deleting review

## REVIEWS' COMMENTS

### View comments on reviews

  - As a user, I want to be able to view comments associated with a reviews. I do this by clicking a button that shows a drop-down  field containing comments. I do this so I can read feedback on the review.


*** Acceptance Criteria ***
* Click on expand comments to view comments on review

### Create a comment on a review
As a logged in user, I want to be able to write a comment on a review
  - Should be easy to write a comment
  - I want to have the comment I wrote pre-filled out in the box if there was an error 

**Acceptance Criteria**
* Must be logged in
* If there as an error, fields should be pre-filled out with user's comment input
* Error message should be displayed denoting errors

### Update Comment on Review
As a logged in user, I want to be able to edit a comment I made on a review
  - When I go to edit the comment, I want my old comment pre-filled out so I can edit it easily 
  - I do not want anyone else to be able to edit my comment
  - I cannot edit my comment to be empty 
  - I want there to be a submit button to click on to confirm updates

**Acceptance Criteria**
* Must be logged in
* Field should be filled out with user's old comment information
* User can only edit their own comments
* If there as an error, field should be pre-filled out with user's input
* Error message should be displayed denoting errors
* Do not let comment field be empty 
* Need submit button 

### Delete Review Comment
As a logged in user, I want to be able to delete any comments I have written on reviews
  - When I am editing a comment, there should be a delete button.
  - When I click the delete button, there should be confirmation 

**Acceptance Criteria**
* Must be logged in
* Can only delete your own comments
* There should be a confirmation for deleting comments
