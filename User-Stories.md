# Users

## Sign Up
- As a new user, I want to register an account using the create-an-account form.
  - When I create a new account on the `/signup` page:
    - I would like to be able to enter my email, username, and password.
    - I would like the website to create my account upon completion of the create-an-account form.
      - So I can access the website and its functionalities. 
  - When I enter invalid data:
    - I would like the form to inform me of the validations I failed to pass.
      - So I can correct the form with valid entries.
  

## Log In
- As a user, I want to be able to log into my account via the log-in form.
  - When I am on the `/login` page:
    - I would like to be able to enter my username/email and password.
    - I would like my credentials to be validated upon completion of the log-in form, 
      - So I can access the website and its functionalities 
  - When I enter invalid data:
    - I would like the form to inform me that my credentials are invalid.
      - So I can re-enter valid log-in information.

## Log Out
- As an authorized user, I want to be able to log out of my account.
  - When I click on "log out":
    - I would like the website to log me out of my account and redirect me to the log-in page or homepage.
      - So I can easily log out and keep my information secure.

## Demo User
- As a user without an account, I want to be able to quickly log-in as a demo user
 - When I click on "Demo User":
  - I would like to be logged into the website with a demo username and password.
    - So I can access the site's functionalities without creating an account.

# Chirps
- Upon a successful log in, I would like to be able to view other user's tweets `/home` as well as create my own tweets.
- I would also like to be able to create `/create`, edit `/edit/:chirpId` and delete my own tweets. 

# Likes
- Upon tweeting a tweet, I would like to have the ability to like `/like` my own tweet and like other user's tweets as well
- I would also like to have the ability to change my mind and unlike `/unlike` certain tweets as well. 

# Comments
- Upon tweeting a tweet, I would like to have the ability to comment on my own tweet `/comment/:chirpId` as well as comment on other user's tweets as well.
- I would also like to edit and delete my comment