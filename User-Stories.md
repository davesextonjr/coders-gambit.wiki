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

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Game

### Play a game.

* As a logged-in user, I want to be able to play a game of chess.
  * When I'm on the `/game/:id` page:
    * I can alternate between black and white and play a game of chess.
      * So that I can play in a game that is both fun and self-improving.

### Read a game.
* As the owner of a game I want to be able to see the current position of the pieces.
  * When I'm on the `/game/:id` page:
    * I can see the position of each piece.
      * So that I don't have to play blindfold chess.



### Update a game

* As a logged-in user, I want to be able to move the pieces of the player whose turn it is.
  * When I'm on the `/game/:id` page:
    * I can move a piece so that its position is maintained.
      * So that I can continue to play the game.

### Deleting a game

* As a logged-in user, I want to be able to delete my past games when I don't want them anymore.
  * When I'm on the `/game/:id` page:
    * I can click "Delete" to permanently delete an old game.
      * So that I can manage my games the way I want.

## Background

### Create a Background.

* As a logged-in user, I want to be able to customize my display.
  * When I'm on the `/` page:
    * I can choose my theme and upload an optional URL.
      * So that I can express my creativity and play in a fun environment.

### Read a background.
* As a logged-in user I want to see my customized display options reflected.
  * When I'm on any page:
    * I can see my theme reflected.
      * So that I can be in my happy place.



### Update a background. 

* As a logged-in user, I want to be able to update my background selection.
  * When I'm on the `/` page:
    * I can choose a new background image.
      * So that I don't get visually bored or so that I can reflect on my changing moods.

