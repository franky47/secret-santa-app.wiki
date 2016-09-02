# Data Model

Firebase is the Single Source of Truth. Both the front-end and the game engine use it to fetch data to display or work with, and update it with their results.

## Front-End

The front-end handles the UX for users to register accounts, sign in with auth providers (Facebook) or email/password credentials, fill up and edit their profile (name, profile picture, preferences, and game-related information such as clothing sizes and center of interests), but also the core of the game UX: creating a new game, joining an existing game, staging area until the game runs and assigns a secret santa for each player, then secret messaging between assignees.

## Engine Back-End

The Engine needs to pull data from Firebase to run the game. This data consists in user information and game information.