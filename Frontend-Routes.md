# User-facing routes

##/login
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

## /hauntlists
### This route allows users to create new hauntlists
Logged in users can create new hauntlists

* POST /hauntlists

## /hauntlists/:id
### I can view a specific hauntlist
I can view all haunts inside my hauntlist and if the user owns the hauntlist, add a haunt to that list

* GET /hauntlists/:id
* POST /hauntlist/:id

## /hauntlists/:id/edit
### User can remove haunts from hauntlist or delete hauntlist
Owner of hauntlist can remove haunts or change the title

* GET /hauntlists/:id/edit
* POST /hauntlists/:id/edit


## /hauntlists/:id/delete
### Owner of hauntlists can delete the list
While editing the hauntlist user can click delete button

* POST /hauntlists/:id/delete


POST /fauxtweets
/fauxtweets/:id
This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the FauxTweet, this page also displays an update and delete button. Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments. The logged in owners of those FauxComments can update or delete them.

GET /fauxtweets/:id
POST /fauxtweets/:id/fauxlikes
DELETE /fauxtweets/:id/fauxlikes
POST /fauxtweets/:id/fauxcomments
DELETE /fauxtweets/:id/fauxcomments