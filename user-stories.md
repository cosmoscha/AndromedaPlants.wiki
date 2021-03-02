# Login

---

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Login Questions

- Will the user enter a username or an email address to login?

  - User will login via email and password.

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- What happens if the user doesn't exist yet?

  - Display the message "User authentication failed. Please try again."

- What happens if the user enters the wrong password?

  - Display the message "User authentication failed. Please try again."

- Should logging in use session-based or use token-based authentication?

  - We will use token-based authorization for now

## Login Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button

   - **Then** I will be redirected to the homepage at the "/" route.

5. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

6. **Given** that I am an unauthorized user
   - **When** I am at the "/login" route
   - **Then** I can click a button to register an account at the "/register" route

# Signup


As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Bad Reads.

## Signup Questions

- Will the user enter a username and an email address to signup?

  - The user will need a username (alias) and an email address to signup

- Will we confirm their password during signup?

  - Yes. We will require the user to enter their password twice.

- What routes should we use for signup?

  - We will use "/register" route

- Where should the user be redirected after signup?

  - The user should be redirected to "/" route

- What happens if the user with the username or email already exists?

  - If the username exists, the user will be prompted with a message that says "That username already exists, please choose another"
  - If the email exists, the user will be prompted with a message that says "That email already exists, please choose another"
  - The correct form fields will not reset except for the ones that drew an error

- What happens if the user enters the wrong password confirmation?
  - The user will be prompted with a message that says "Passwords must match"

## Signup Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the /signup route
   - **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message User with that email or username already exists.

3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message Password must be at least 6 characters long.

4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button

   - **Then** I will be redirected to the homepage at the / route.

5. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the / route
   - **Then** I will still be logged in

# Demo User

---

As a first-time user who just wants to demo Bluebird, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Bluebird without having to go through the trouble of creating a new account.

## Demo User Questions

- Will the user enter a username or an email address to login?

  - User will login via email 'demo@demo.com' and password 'password'

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- What happens if the user doesn't exist yet?

  - Display the message User authentication failed. Please try again.

- What happens if the user enters the wrong password?

  - Display the message User authentication failed. Please try again.

- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Demo User Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

# Logout

---

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- how will the user logout?

  - by clicking a logout button

- where will the user redirect after logging out?

  - redirect to the root '/' route as an unauthorized user

## Logout Acceptance Criteria

1. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unathorized user

2. **Given** that im a logged-in user

   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route

# Buyers

---

## Buyer questions

- what will unauthorized buyers be able to do?

  - users should be able to view and purchase products

- what will authorized buyers be able to do?

  - authorized users will be able to store their address for faster checkout as well as leave reviews and ratings on products already purchased

- how will buyers discover products available for purchase?

  - buyers can either navigate the sidebar or search for the product they want

- how will buyers be able to purchase products?

  -buyers will add products to their shopping cart and check them out to purchase them


- what inputs can buyers make?

  --buyers can add items to a shopping cart

## Buyers Acceptance Criteria

1. **Given** that im a logged-in buyer

   - **When** I checkout my products
   - **Then** the userProduct entries will be created and saved in the database

2. **Given** that im a logged-in buyer

   - **When** I checkout my products
   - **Then** I will have my previous address saved or have the option to save my address for future use

3. **Given** that im a logged-out buyer
   
   - **When** I navigate the website
   - **Then** I will still have access to view the products

4. **Given** that im a logged-in buyer
   
   - **When** I add items to the shopping cart
   - **Then** an Orders table with a user and product key will be created OR I will store it in the sessionStore

5. **Given** that im a logged-in buyer
   
   - **When** I checkout items
   - **Then** entries for userProducts(purchase history) will be created and Orders entries related to that user will be deleted


# Products

---

## Product questions

- who will be able to view products?

  - anyone can view the products

- What information will products contain?

  - products will have a description, the name, and the photo of the product as well as the quantity available 
  - products will have a review and rating from other users

## Products Acceptance Criteria

1. **Given** that im a logged-out buyer

   - **When** I navigate through the site
   - **Then** I will be able to view all products available

2. **Given** that im a logged-out buyer

   - **When** I navigate to the product
   - **Then** I will be able to view details about the product

3. **Given** that im a logged-in buyer

   - **When** I navigate to the product
   - **Then** I will be able to post reviews and ratings on previously purchased products


# Search for users (and tags)

As a logged-in user, I want to be able to search for other users (and posts related to a tag)

## Questions
 * What routes will be used for searching?
    * The `/search?=` route will be used to search for products
 * What will users see after a search query?
    * Users will see only a username, profile picture
 * What will happen if you search for a user that does not exist?
    * Users will see a message that states, `User not found`
 * How will users be able to search for other users?
    * Users will search for other users by username

## Acceptance Criteria
 1. Given that I'm a logged-in user and
    * When I'm on the `/` route
    * Then I will see a search bar at the top of the page that I can fill out with a search term
    * And when I press `Enter`, I will be redirected to the `/search?=` route
 2. When I'm on the `/search?=` route
    * Then I will see a list of all users with usernames that match the search query





