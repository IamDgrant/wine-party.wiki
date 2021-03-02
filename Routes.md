User-facing routes
* [`/users/login`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#login)
* [`/users/logout`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#logout)
* [`/users/signup`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#signup)
* [`/users/:id`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#usersid)
* [`/hosts/:id`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#hostsid)
* [`/reviews`](https://github.com/IamDgrant/wine-party/wiki/Frontend-Routes#reviews)

## `/users/login`
Login Page

**Routes Used**
* GET `/users/login` -- _show form to login_
* POST `/users/login` -- _login user_

## `/users/logout`
Logout button in navbar, authentication required to access

**Route Used**
* GET `/users/logout` -- _logout user_

## `/users/signup`
Sign Up page

**Routes Used**
* GET `/users/sign-up` -- _show form to create user_
* POST `/users/sign-up` -- _create user and login user_

## `/users/:id`
Authentication required to access

Navigation bar

******

**Stretch Route**
* GET `/users/:id/reviews` -- _show all reviews a user has written_

## `/hosts/:id`
Authentication required to access

Navigation bar, list hosts, details for specified host, review host, reserve host (add to event)
* Stretch: host delete button

**Routes Used**
* GET `/events` -- _list all events with details (name, description), default ordered by event date_
* GET `/events/new` -- _show form to create event
* POST `/events` -- _create event
* GET `/events/:id` -- _show specified event with details (name, location, description, host)_
* GET `/events/:id/edit` -- _show form to edit event

## `/reviews`
Authentication required to access

Navigation bar, form to review a host

**Routes Used**
* GET `/reviews/new` -- _show review form_
* POST `/reviews` -- _create review_
* GET `/reviews/:id/edit` -- _show form to edit review
