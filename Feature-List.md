# User Auth

- Login
  - Display form to user allowing them to enter account info and register.
  - Make POST request with newly acquired info, send to DB to create new row on Users table.
  - Utilize csurf protection when making POST request.
- Logout
  - If user is logged in, display simple button allowing users to log out.
  - Delete session token that contains the info on currently logged in user.
- Demo User
  - Display "Demo User" button, sends POST request containing pre-defined info for a sample user
  - Send request to specific server route that contains hardcoded info for the pre-defined Demo User

# Canvas

- Users are able to interact with an in-app canvas to create their own drawings
- Canvas includes tools to select line color, line thickness, and background color
- Canvas page will allow users to immediately save their creations via a save button

# Drawings

- Once a user has uploaded a drawing, they will be able to access it on their profile page
- Users can follow other users to receive a feed of their favorite users' latest drawings
- Users can "like" and comment on each drawing

# Comments

- When looking at a drawing, users can leave a brief thought on the drawing's page in the form of a comment
- All users comments are visible to all other users

# Followers/Following

- Users are able to follow one another if they wish to keep up with each others' drawings
- When a following a certain user, the logged-in user's homepage will display their drawings
