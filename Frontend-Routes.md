# User-facing routes

## /login
### Log in page
This page displays a log in form

* GET /login
* POST /login

## /signup
### Sign up page
This page displays a signup form.

* GET /signup
* POST /signup

## /
### This is the splash / 10 most recent haunts page. 
Users can navigate to specific haunts. Users can navigate to their profile

* GET /

## /haunts
### This page displays all the haunts
Users can browse through all the haunts

* GET /haunts

## /haunts/:id
### This page displays details of a specific haunt
Users can see the haunts reviews, rating, and a picture of the property. Logged in users can post reviews of the haunt

* GET /haunts/:id

## /reviews/new
### This is a form page to create a review for a haunt
Users can score and write a text about a haunt

* GET /reviews/new

## /reviews
### This route is used to create a review
Users can create a review for a haunt

* POST /reviews
* PUT/PATCH /reviews
* DELETE

## /reviews/:id/edit
### Show a form to edit a review
This allows you to view a form to edit or delete a review that you own

* GET /reviews/:id/edit

## /hauntlists
### This route allows users to create new hauntlists
Logged in users can create new hauntlists

* POST /hauntlists

## /hauntlists/:id
### I can view a specific hauntlist
I can view all haunts inside my hauntlist and if the user owns the hauntlist, add a haunt to that list

* GET /hauntlists/:id
* PUT/PATCH /hauntlists/:id
* DELETE /hauntlists/:id

## /hauntlists/:id/edit
### User can remove haunts from hauntlist or delete hauntlist
Owner of hauntlist can remove haunts or change the title

* GET /hauntlists/:id/edit

## /users/:id
### View a specific user page
Shows a user profile page

* GET /users/:id

## /users/:id/edit
### Edit user options or delete the user
A user can edit or delete their own account

* GET /users/:id/edit

## /users
### Edits of users submitted here
When a user submits a user edit form PUT/PATCH/DELETE to users

* PUT/PATCH /users
* DELETE /users
