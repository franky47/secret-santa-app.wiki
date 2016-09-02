Firebase is the Single Source of Truth. Both the front-end and the game engine use it to fetch data to display or work with, and update it with their results.

## Front-End

The front-end handles the UX for users to register accounts, sign in with auth providers (Facebook) or email/password credentials, fill up and edit their profile (name, profile picture, preferences, and game-related information such as clothing sizes and center of interests), but also the core of the game UX: creating a new game, joining an existing game, staging area until the game runs and assigns a secret santa for each player, then secret messaging between assignees.

### Scenarios & Workflows

#### Sign In with Facebook
1. App loads. `getRedirectResult => null`
2. User clicks `Sign In with Facebook` button.
3. Firebase API call `auth.signInWithRedirect(FacebookAuthProvider)`
4. Facebook sign-in / app approval.
5. App loads after redirection, `Firebase.auth.getRedirectResult => user`, router starts.
6. Firebase auth callback `authChanged(user)`
7. Store user to `state.auth.user`
8. Vuex auth plugin sees the change of user.
  1. Create the user in database if not existing.
  2. Update the user info in database.

It has to be noted that `Firebase.auth.getRedirectResult` is called only at the loading of the app and, as its name implies, will return non-null values only when coming back from a successful redirection from one of the auth providers. Therefore, its value should not be used.

The main source of auth truth coming from Firebase is accessed through the `authChanged` callback.

#### Register with email/password + extra info (name, profile picture)
1. User clicks `Register` button after filling valid form.
2. Firebase API call `auth.createUserWithEmailAndPassword`
3. API call returns with user id and empty info.
4. Firebase auth callback `authChanged(user)`
5. Store user to `state.auth.user`
6. Vuex auth plugin sees the change of user.
  1. Create the user in database if not existing.
  2. Update the user info in database.

The trick here is that registering a new account automatically signs in the user. The `auth.createUserWithEmailAndPassword` Firebase API call returns with the user info (newly created ID).

The `authChanged` callback fires a bit later in the process.

If we chain the return of `auth.createUserWithEmailAndPassword` to profile update (name, profile picture), then the `authChanged` callback will contain the right information. The issue with this approach is that it takes a different path than when updating user information from the Profile view (see below).

#### Sign in with email/password

#### Sign Out

#### Update user profile
1. User requests the `/profile` view.
2. View binds its data to the state, read-only, to display the initial state.
3. User performs some edits and clicks `Update Profile`
4. Firebase API call `auth.updateUserProfile`, returns nothing, `authChanged` is not called.
5. Call `authChanged` manually with `merge(current_user, new_profile)` ? 
6. Store user to `state.auth.user`
7. Vuex auth plugin sees the change of user.
  1. Create the user in database if not existing
  2. Update the user info in database.

Here the trick lies with what to do once the update API call returns. To keep a single-branched workflow, we need the `authCallback` to be the source of truth for auth information (*what about user info?*)

## Engine Back-End

The Engine needs to pull data from Firebase to run the game. This data consists in user information and game information.