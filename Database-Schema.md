<img src="Schema.PNG">

In order to maintain a streamlined user experience, this app utilizes a minimalist schema to keep things simple.

## Users

When a user signs up for a new account, a new row is created on the Users table. For security purposes, the raw password itself is not saved to the database. When creating an account, a user's password is hashed through the Bcrypt NPM package.

Upon subsequent login attempts, the raw password will again be run through Bcrypt to ensure the hashed value matches what was originally stored.

## Follows

Keeps tracks of users being followed as well as the users who are following them. The purpose of this table is to determine what content a given user will be presented with when they browse their front page.

## Drawings

The backbone of this application. Users can interact with a canvas element to create their own artwork, which is then stored into the database as text via the modified canvas' DATA_URI property.

## Drawing_Likes

A simple through-table to allow users to "like" a given drawing as well as display the total number of "likes" on each drawing.

## Comments

Each drawing will allow users to leave comments. This table holds the comment text information and bridges the gap between the given drawing and the user who commented on it.
