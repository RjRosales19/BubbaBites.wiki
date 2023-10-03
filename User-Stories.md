## User Stories
## Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    *  I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      *  So that I can seamlessly access the site's functionality

  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

  * While on any page of the site:

    * I can log out of my account and be redirected to a page displaying BubbaBites/Restaurants.
      * So that I can easily log out to keep my information secure.


## 1. Restaurants

## Create Restaurant
* As a logged in user, I want to be able to create a new Restaurant.
  * When I'm on the /new-restaurant page:
    * I can create and submit a new Restaurant.
      * In order to attract hungry customers

## Viewing Restaurants
* As a logged in or logged out user, I want to be able to view a selection of restaurants

  * When I'm on the /restaurants page:
    * I can view the 6 nearest restaurants.
      * In order to decide what type of food I'm craving...

* As a logged in or logged out user, I want to be able to view a specific Restaurant and its associated Menu Items and Reviews.

  * When I'm on the /restaurants/:id page:
    * I can view the content of the Restaurant, as well as the associated Menu Items and Reviews.
       * In order to satisfy my hunger, I can add Menu Items to my Shopping Cart, and create an an awesome review for the restaurant.

## Updating Restaurant
* As a logged in user and owner, I want to be able to edit my Restaurant by clicking an Edit button
  * When I'm on the /restaurants/:id/edit:
    * I can click "Edit" to make permanent changes to the Restaurant I own.
      * In order to fix errors I have created in my restaurant

## Deleting Restaurant
* As a logged in user and owner, I want to be able to delete my Restaurant by clicking a Delete button
  * When I'm on the /restaurant/:id :
    * I can click "Delete" to permanently delete a Restaurant I have created
      * So that when it's not attracting customers, I can remove it.

## 2. Reviews

## Create Reviews
* As a logged in user, I want to be able to post new Reviews.
  * When I'm on the /restaurants/:id page:
    * I should be able to click on the "create a Review" button.
    * I can write and submit a new review for a Restaurant.
    * So that I can share my thoughts and rating about the food from the restaurant.

## Viewing Reviews

* As a logged in or logged out user, I want to be able to view a selection of the most recent reviews on a Restaurant.
  * When I'm on the /restaurants/:id page:
    * I can view the most recent created reviews.
      * So that I can see what the other customers think about the restaurant.

## Updating Reviews

* As a logged in user and owner, I want to be able to edit my review by clicking an Edit button
  * When I'm on the /reviews/:id :
    * I can click "Edit" to make permanent changes to a review that I have created
      * In order to fix any errors, I have reviewed when I was hungry.

## Deleting Reviews
* As a logged in user and owner, I want to be able to delete my reviews by clicking a Delete button
   * When I'm on the /reviews/:id :
     * I can click "Delete" to permanently delete a review I created
       * In order to delete, any bad reviews I have given when I was hangry.