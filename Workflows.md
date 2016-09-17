## Sign In with Facebook
1. App loads. `getRedirectResult => null`
2. User clicks `Sign In with Facebook` button.
3. Firebase API call `auth.signInWithRedirect(FacebookAuthProvider)`
4. Facebook sign-in / app approval.
5. App loads after redirection, `Firebase.auth.getRedirectResult => user`, router starts.
6. Firebase auth callback `authChanged(user)`
7. Store user to `state.auth.firebaseUser`
8. Vuex user plugin sees the change of auth/user.
  1. Create the user in database if not existing.
  2. Update the user info in database.

It has to be noted that `Firebase.auth.getRedirectResult` is called only at the loading of the app and, as its name implies, will return non-null values only when coming back from a successful redirection from one of the auth providers. Therefore, its value should not be used.

The main source of auth truth coming from Firebase is accessed through the `authChanged` callback.

## Register with email/password + extra info (name, profile picture)
1. User clicks `Register` button after filling valid form.
2. Firebase API call `auth.createUserWithEmailAndPassword`
3. API call returns with user id and empty info.
4. Firebase auth callback `authChanged(user)`
5. Store user to `state.auth.firebaseUser`
6. Vuex user plugin sees the change of user.
  1. Create the user in database if not existing.
  2. Update the user info in database.

The trick here is that registering a new account automatically signs in the user. The `auth.createUserWithEmailAndPassword` Firebase API call returns with the user info (newly created ID).

The `authChanged` callback fires a bit later in the process.

## Sign in with email/password

## Sign Out

## Update User Profile
1. User requests the `/profile` view.
2. View binds its data to the state, read-only, to display the initial state.
3. User performs some edits and clicks `Update Profile`
4. Firebase API call `auth.updateUserProfile`, `authChanged` is called explicitly with updated info (as Firebase itself does not call it for profile updates).
6. Store user to `state.auth.firebaseUser`
7. Vuex user plugin sees the change of user.
  1. Create the user in database if not existing
  2. Update the user info in database.

