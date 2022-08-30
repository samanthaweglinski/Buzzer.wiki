## Users

### Sign Up
- As a new user, I want to register an account using the create-an-account form.
  - When I create a new account on the /signup page:
    - I would like to be able to enter my email, username, and password.
    - I would like the website to create my account upon completion of the create-an-account form.
      - So I can access the website and its functionalities. 
  - When I enter invalid data:
    - I would like the form to inform me of the validations I failed to pass.
      - So I can correct the form with valid entries.
  

### Log In
- As a user, I want to be able to log into my account via the log-in form.
  - When I am on the /login page:
    - I would like to be able to enter my username/email and password.
    - I would like my credentials to be validated upon completion of the log-in form, 
      - So I can access the website and its functionalities 
  - When I enter invalid data:
    - I would like the form to inform me that my credentials are invalid.
      - So I can re-enter valid log-in information.

### Log Out
- As an authorized user, I want to be able to log out of my account.
  - When I click on "log out":
    - I would like the website to log me out of my account and redirect me to the log-in page or homepage.
      - So I can easily log out and keep my information secure.

### Demo User
- As a user without an account, I want to be able to quickly log-in as a demo user.
  - When I click on "Demo User":
    - I would like to be logged into the website with a demo username and password.
      - So I can access the site's functionalities without creating an account.



## Buzzes

### Create Buzzes

* As a logged in user, I want to be able to post new Buzzes.
  * When I'm on the `/new-buzz` page:
    * I can write and submit a new Buzz.
      * So that I can share my thoughts and memes with my friends.

### Viewing Buzzes

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Buzzes.
  * When I'm on the `/buzzes` page:
    * I can view the ten most recently posted Buzzes.
      * So that I can read and interact with the thoughts and memes of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific Buzz and its associated comments and likes.
  * When I'm on the `/buzzes/:id` page:
    * I can view the content of the Buzz, as well as the associated comments and likes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Buzzes

* As a logged in user, I want to be able to edit my Buzzes by clicking an Edit button associated with the Buzz anywhere that Buzz appears.
  * When I'm on the `/buzzes`, `/buzzes/:id`, or `/users/:id/buzzes` pages:
    * I can click "Edit" to make permanent changes to Buzzes I have posted.
      * So that I can fix any errors I make in my Buzzes.

### Deleting Buzzes

* As a logged in user, I want to be able to delete my Buzzes by clicking a Delete button associated with the Buzz anywhere that Buzz appears.
  * When I'm on the `/buzzes`, `/buzzes/:id`, or `/users/:id/buzzes` pages:
    * I can click "Delete" to permanently delete a Buzz I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Comments

### Create Comments

* As a logged in user, I want to be able to post new comments.
  * When I'm on the `/buzzes`, `/buzzes/:id`, or `/users/:id/buzzes` pages:
    * I can write and submit a new comment.
      * So that I can share my thoughts and memes with my friends.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a specific Buzz and its associated comments.
  * When I'm on the `/buzzes/:id` page:
    * I can view the content of the Buzz, as well as the associated comments and likes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment anywhere that comment appears.
    * I can click "Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors I make in my comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment anywhere that comment appears.
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Profile Page

### Create Profile Page

* Signing up as a user will also create a profile page.

### Viewing Profile Page

* As a logged in user, I want to be able to view my buzzes and personal information.
* As a logged in user, I can also view other users' buzzes on their profile page. 

### Updating Profile Page

* As a logged in user, I want to be able to edit my user info by clicking an Edit button on the profile page.
    * I can click "Edit" to make permanent changes to my personal information.
      * So that I can update my user info as my life changes.


## Likes 

### Create Likes
* As a logged in user, I want to be able to like a Buzz.
    * I can click the like, or heart icon, to like a buzz.

### Viewing Likes
* As a logged in user, I want to be able to see whether or not I have liked a buzz.

### Updating Likes
* As a logged in user, I want to be able to update whether or not I like a buzz.
    * I can click the like, or heart icon, to like a buzz.
    * I can click the like, or heart icon, to unlike a buzz if it was previously liked.

### Deleting Likes
* As a logged in user, I want to be able to unlike, or remove, my like from a Buzz.
    * I can click the like, or heart icon, to unlike a buzz if it was previously liked.

## Followers (Bonus)
* As a logged in user, I want to be able to follow and unfollow users. 

## Search Bar (Bonus)
* As a logged in user, I want to be able to search for keywords that are contained in specific Buzzes. 