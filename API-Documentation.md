API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend

## /hauntlists/:id
On a haunt page, a logged in user can add a haunt to an already existing hauntlist by pressing a button. This occurs without the need to reload a page.
A logged in user can delete a haunt from the hauntlist edit page without it reloading.

* PUT/PATCH /hauntlists/:id
* DELETE /hauntlists/:id

## /reviews
A logged in user can create a review for a haunt without reloading the page.

* POST /reviews

## /reviews/:id
A logged in user can edit or delete reviews they have posted.

* PUT/PATCH /reviews/:id
* DELETE /reviews/:id

## /comments
A logged in user can create a review comment without reloading the page.

* POST /comments

## /comments/:id
A logged in user can edit or delete a review comment that they own without reloading the page.

* PUT/PATCH /comments/:id
* DELETE /comments/:id