# WSCO User Stories

## USERS

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

* When I'm on the /signup page:
1. I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
2. I would like the website to log me in upon successful completion of the sign-up form.
3. So that I can seamlessly access the site's functionality

* When I enter invalid data on the sign-up form:
1. I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
1. I would like to be able to enter my email and password on a clearly laid out form.
2. I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality

* When I enter invalid data on the log-up form:
1. I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

* When I'm on either the /signup or /login pages:
1. I can click on a Demo User button to log me in and allow me access as a normal user. So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

* While on any page of the site:
1. I can log out of my account and be redirected to a page displaying the index page. So that I can easily log out to keep my information secure.


## POSTS

### Create Post
* As a logged in user, I want to be able to post new images to the users WSCO feed page

* When I'm on the /gallery page:
1. I can view all of a user's posts so that I can interact with the user's post by creating a comment or adding the post to a user collection

### Viewing Posts
*As a logged in or logged out user, I want to be able to view any user's feed page and click on a particular post

* When I'm on the /:username/gallery/:postId page with a LOGGED OUT User:
1. I can view the post content, caption, and comments

* When I'm on the /:username/gallery/:postId page with a LOGGED IN User:
1. I can view the post content, caption, and comments as well as leave a comment and add the post to the signed in user's collection

### Updating Posts
* As a logged in user, I want to be able to edit my WSCO post by clicking on the post details page (/:username/gallery/:postId) and clicking on a edit button
1. When I click the "Edit" button, I want to make permanent changes to either the caption or the photo image of the post
2. I want error checking validation for photo URL to make sure its a proper image, and I want caption to have a length constraint

### Deleting Posts
* As a logged in user, I want to be able to delete my WSCO posts by clicking a Delete button associated with the Post when navigating to /feed/:postId

* When I am on the /:username/gallery/:postId page, I can click a "Delete" button to permanently delete a WSCO post in case the user no longer wants the post

## Journals

### Creating Journals
* As a logged in user, I want to be able to create user journals which are essentially user Photo Albums

* When I'm on the /:username/journal page as a logged in user:
1. I can create a new journal for my gallery that other user's can view by pressing a "Create new Journal" button
2. Journal's will be created through a form that all require images, a title, and a description

### Viewing Journals
* As a logged in or logged out user, I want to be able to view a list of a user's journals.
* When I'm on the /:username/journal page as a logged in or logged out user:
1. I can view a list of the user's journal's

### Updating Journals
* As a logged in user, I want to be able to edit my Journals by clicking an Edit button associated with the journal when clicking on a journal.
* When I'm on the /:username/journals/:journalName page:
 1. I can click "Edit" to make changes to the Journal:
 2. I will be able to update journal photos, that are linked through a JournalPhotos table
 3. I will be able to add a maximum of 10 photos to a jorunal album

### Deleting Journals
* As a logged in user, I want to be able to delete my Journals by clicking a Delete button associated with the Journal when navigating to a journal page.
* When I'm on the /:username/journals/:journalName page:
 1. I will be able to click a "Delete Journal" button that deletes a Journal that I have posted
 2. So I can delete Journals that I no longer want to be public

## Collections

### Viewing Collections
* As a logged in or logged out user, I want to be able to view a User's collection of liked WSCO posts

* When I'm on the /:username:/gallery page as either a logged in or signed out user:
- I can view a paginated number of that user's liked WSCO posts 
 so that I can read and discover new user WSCO account content

### Updating Collections
* As a logged in user, I want to be able to edit my own user collection liked posts

* When I'm on the /:username:/:postId page:
-I want logic to determine if the post is apart of the liked collection
-If the post if part of the user's favorited collection, I want to be able to edit the status from favorited to unfavorited