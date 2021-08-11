## `/login`
This page displays a login form with a regular login option, a demo login option, and access to sign-up for an account.

- GET /login
- POST /login

## `/signup`
This page displays a signup form.

**Sign up page**
- GET /signup
- POST /signup

## `/`
This page displays photo feed if logged in, otherwise redirect to login/signup
- GET /

## `/post/:id`
This page displays the specific post and post details that was clicked on

## `/post/new`
This page allows user to upload a new post. Redirects use back to homepage - displaying post chronologically 

## `/user/:id`
This page redirects you to a users profile page.

## `/user/:id/edit`
This page is where user can edit their bio (bonus: change username/profile pic)

## `/user/:id/followers`
This page displays all users followers

## `/user/:id/following`
This page displays all users followings

