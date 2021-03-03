# Login

As an unauthorized user, I want to be able to login to the website so that I can access the canvas and all users' drawings.

## Questions

- What information do I need to login?
  - Users need a username and password to login.
- What routes should I use to login?
  - Users can login via /login route. While logged out, the root route will redirect here.
- Where will I be redirected after login?
  - Users are redirected to home page after logging in.
- Can I use OAuth authentication via a third party?
  - Maybe in the future.
- What will happen if I try to login without an account?
  - Users receive a login failed message.
- What happens if I enter the wrong password?
  - Users receive a login failed message.
- Can I change or reset my password?
  - Maybe in the future.

## Login Acceptance Criteria

**Given** that I'm a logged-out user:

- **When** I'm on the /login route
  - **Then** there will be a form with fields for me to enter my username and passowrd, and a login button.
- **When** I try to fill out the form with an invalid email and password combination and press enter or press the login button
  - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
- **When** I try to fill out the form with a username that doesn't exist and press enter or press the login button
  - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
- **When** I try to fill out the form with a valid email and password and press enter or the login button
  - **Then** I will be redirected to the home page.
- **When** I refresh the homepage at the "/" route
  - **Then** I will still be logged in.

# Signup

As an unauthorized user, I want to be able to create an account, so that I can access Bit Flicks.

## Signup Questions

- What information do I need to provide for an account?
  - Users need to provide a username, email, and password.
- What kind of characters need to be in a password?
  - The password must contain upper and lower case letters, at least one number, and a special character.
- How long of a password do users need to provide?
  - Users need to choose a password at least 8 characters long.
- What route does the user sign up at?
  - Users can use the "/signup" route
- Are users automatically logged in after registering?
  - Users are logged in and redirected to the home page.
- What happens if a user tries to sign up with a username or email that is already in use?
  - The user is displayed a list of errors explaining the situation.
- What happens if the confirmed password does not match?
  - The user is displayed a message that says their passwords do not match.

## Signup Acceptance Critera

**Given** that I'm user who has not signed up yet:

- **When** I'm on the "/signup" route
  - **Then** there will be a signup form with email, username, and password fields and a signup button to sign up for the app.
- **When** I try to fill out the form with an email or username that already exists
  - **Then** I will see a message that a user with that email or username already exists.
- **When** I try to fill out a password that is shorter than 8 characters
  - **Then** I will see a message that my password needs to be longer than 8 characters.
- **When** If I try to choose a password that does not have uppercase characters, numbers, or special characters
  - **Then** I will see a message that describes the password rules for cased characters, numbers, and special characters.

**Given** that I am a user that just signed up:

- **When** I first sign up
  - **Then** I will be redirected to the home page as a logged-in user.

# Logout

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- How does the user log out?
  - By clicking a logout button.
- Where is the user redirected after logging out?
  - Redirected to the login page as an unauthorized user.

## Logout Acceptance Criteria

**Given** that I'm a logged in user:

- **When** I hit the logout button
  - **Then** the server will activate the '/logout' path and redirect me to the home page as unauthorized user

# Canvas

As a logged-in user, I want to be able to use the canvas to create drawings.

## Canvas Questions

- How can users reach the canvas?
  - On the navbar, there is a button to create a new post that routes users to the canvas' page
- What kind of functionality does the canvas have?
  - The canvas will let users select colors for background as well as a line tool. Users can also select the width of the line they're drawing with. The canvas is compatible with both mouse and touch screen inputs.
- How can I save my drawing?
  - On the canvas page, there's a button to save a picture that will upload the drawing to a user's profile page. The user can also right-click the canvas to save their drawing to their device as a PNG image file.

## Canvas Acceptance Criteria

**Given** that I'm a logged-in user:

- **When** I want to access the canvas
  - **Then** I'll click the "New Drawing" button and get re-routed to the canvas' page
- **When** I want to create a drawing
  - **Then** I will navigate to the canvas' page and begin using my mouse or touch screen on the designated canvas area to begin creating
- **When** I want to save my drawing to my profile
  - **Then** I will click the "Save" button next to the canvas

# Drawings

As a logged-in user, I want to be able to access drawings and like and comment on them

## Drawings Questions

- How can I find my own drawings?
  - Users can navigate to their own profile page to see a list of their own drawings
- How can I view other users drawings?
  - Users can navigate to any other user's profile page to see a list of their drawings. If they choose, users can then follow any other user to be able to receive a feed of their drawings on the home page
- How can I see other users comments on a drawing?
  - Users can navigate to the drawing's page to see a list of all the comments other users had left on the given drawing
- How can I like a drawing?
  - Users can navigate to the drawing's page and click the heart icon to like a drawing
- How can I unlike a drawing?
  - Users can navigate to the page of any drawing they've liked and click the heart icon to unlike the drawing

## Drawings Acceptance Criteria

**Given** that I'm a logged-in user:

- **When** I want to view my drawings
  - **Then** I'll go to my profile page and see a list of every drawing I've created
- **When** I want to delete one of my drawings
  - **Then** I will navigate to that drawing's page and click the trash icon next to my drawing
- **When** I want to see what other users are drawing
  - **Then** I will navigate to that user's page and look through their drawings or follow them to see their latest drawings on my homepage

# Comments

As a logged-in user, I want to be able to leave comments on drawings

## Comments Questions

- How can I leave a comment on a specific drawing?
  - Users can go to any drawing's page and click the comment button to leave a comment
- How can I delete one of my comments?
  - Users can go to the page of the drawing they commented on and click a delete button next to the comment they wish to erase
- How can I see other users comments on a drawing?
  - Users can navigate to the drawing's page to see a list of all the comments other users had left on the given drawing

## Comments Acceptance Criteria

**Given** that I'm a logged-in user:

- **When** I want to create a new comment
  - **Then** I'll go to the page for the drawing I want to leave a comment on and click the button that allows me to create a new comment
- **When** I want to delete one of my comments
  - **Then** I will navigate to that drawing's page and click the trash icon next to my comment
- **When** I want to see what thoughts other users had on a drawing
  - **Then** I will navigate to that drawing's page and add simply read all the comments other users have published

# Follows

As a logged-in user, I want to be able to follow other users to keep up with their latest drawings

## Follows Questions

- How can I follow a user?
  - Users can navigate to any other user's profile page and simply click the "Follow" button
- How can I unfollow a user?
  - Users can navigate to any followed user's profile page and simply click the "Unfollow" button

## Follows Acceptance Criteria

**Given** that I'm a logged in user:

- **When** I want to follow a user
  - **Then** I'll navigate to that user's profile page and click on the "Follow" button
- **When** I want to unfollow a user
  - **Then** I'll navigate to that user's profile page and click on the "Unfollow" button
