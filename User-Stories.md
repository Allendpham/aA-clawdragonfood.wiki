# User Stories

## Users - AUTH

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
    * I can log out of my account and be redirected to a page displaying favorite products.
      * So that I can easily log out to keep my information secure.

## Carts - MVP

### Create a Cart
* As a logged in user, I want to be able to create a cart with items.
  * When I'm on any given /products/:productId page:
     * I can select a quantity and add that product to my cart
        * So that I can purchase slurpable favorites

### Viewing a Cart
* As a logged in user, I want to be able to view my cart.
  * When I'm on the /cart page:
     * I can view my carts items, quantities, and total price
       * So that I can read and think about the items I am about to purchase

### Update A Cart
* As a logged in user, I want to be able to edit my cart clicking a button to edit quantities
  * When I'm on the /cart page:
     * I can click a field under "Quantity" to change the number of each item I plan to purchase
        * So that I can fix any errors I made in adding items to my cart.

### Delete A Cart
* As a logged in user, I want to be able to delete my cart items by clicking a Remove button associated with each cart item
  * When i'm on the /cart page:
     * I can click "Remove" to delete that cart item from my cart.
       * So that when I realize I do not have enough money, I can easily remove an item. 

## Reviews - MVP

### Create a Review
* As a logged in user, I want to be able to create a review on a product listing.
  * When I'm on any given /products/:productId page:
     * I can write and submit a new review.
        * So that I can share my thoughts with all customers and company. 

### Viewing a Review
* As a logged in user or logged out user, I want to be able to view a product's reviews.
  * When I'm on the /products/:productId page:
     * I can view the products reviews from myself and other users.
       * So that I can read and think about the items I am about to purchase.

### Update A Review
* As a logged in user, I want to be able to edit my review.
  * When I'm on the /products/:productId page:
     * I can click an Edit button associated with my review.
        * So that I can fix any errors I made when creating the review.

### Delete A Review
* As a logged in user, I want to be able to delete my review by clicking a delete button associated with each review
  * When I'm on the /products/:productId page:
     * I can click "Delete" to delete that review.
       * So that when I realize I shouldn't have posted my review publicly, I can easily remove it.