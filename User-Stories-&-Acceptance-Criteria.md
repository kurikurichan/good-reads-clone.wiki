# User Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the 
  site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a login page.

## DeedLists

### Create deedlists
- As a logged in user, I want to be able to post new deedlists
  - When I'm on the `/new-deedlist` page:
    - I can write and submit a new deedlist

### View deedlists
- As a logged in or logged out user, I want to be able to view a selection of the most recent deedlists.
  - When I'm on the /deedlists page:
    - I can view the ten most recently posted deedlists.

### Updating deedlists
- As a logged in user, I want to be able to edit my deedlists by clicking an Edit button associated with the deedlist on that deedlist page.
  - When I'm on the /deedlist/:id, or /users/:id/deedlist pages:
    - I can click the status to make a change to the deed's status I have posted.

### Deleting deedlists
- As a logged in user, I want to be able to delete my deedlists by clicking a Delete button associated with the deedlist on that deed's edit page.
  - When I'm on the /deedlist/:id/edit page:
    - I can click "Delete" to permanently delete a deedlist I have posted.

## Deed

### View deed
- As a logged in or logged out user, I want to be able to view a specific deed and its associated deed reviews and those deed review's comments.
  - When I'm on the /deed/:id page:
    - I can view the content of the deed, as well as the associated deed review and deed review comments.
