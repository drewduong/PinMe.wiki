# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Pins

### Create Pins
* As a logged in user, I want to be able to create new Pins.
  * When I'm on the '/pins/new' page:
    * I can write and submit a new pin.
      * So that I can share my thoughts in an aesthetic way to capture clicks and views from other users.

### Viewing Pins
* As any user, I want to be able to view all pins
  * When I'm on the '/pins' page:
    *I can view the ___ most recently posted pins.
      * So that I can read and interact with the pins of fellow users

* As any user, I want to be able to view a specific pin and its associated details of the post.
  * When I'm on the '/pins/:id' page:
    * I can view the content of the pin, as well as the associated details of the post.
      * So that I can read and interact with the pins of other users

### Updating Pins

* As a logged in user, I want to be able to edit my pins by clicking an edit button associated with my pin anywhere my pin appears.
  * When I'm on the '/pins/:id' or '/users/:id/pins' page:
    * I can click "Edit" to make permanent changes to pins I have posted.
      * So that I can fix any errors I made in the process of creating the new pin

### Deleting Pins

* As a logged in user, I want to be able to delete my pins by clicking a delete button associated with my pin anywhere my pin appears.
  * When I'm on the '/pins/:id' or '/users/:id/pins' page:
    * I can click "Delete" to permanently delete a pin I have posted.
      * So that when I realize my pin was horribly created, I can easily remove it.

## Boards

### View Boards
* As a logged in user, I want to be able to view new boards.
  * When I'm on the '/user/:id' page:
    * I can view my boards.
      * So that I can see all my boards in one place.

### Create Boards
* As a logged in user, I want to be able to post new boards.
  * When I'm on the '/user/:id' page:
    * I can write and submit a new board.
      * So that I can organize the pins that interest me.

### Updating Boards

* As a logged in user, I want to be able to edit my boards by clicking an edit button associated with my board anywhere my board appears.
  * When I'm on the '/users/:id' page:
    * I can click "Edit" to make permanent changes to boards I have made.
      * So that I can re-organize what's inside my board

### Deleting Boards

* As a logged in user, I want to be able to delete my boards by clicking a delete button associated with my board anywhere my board appears.
  * When I'm on the '/users/:id' page:
    * I can click "Delete" to permanently delete a board I have posted.
      * So that when I realize my board serve me no more value, I can easily remove it.
