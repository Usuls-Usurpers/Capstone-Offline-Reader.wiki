Firebase SDK Authentication

To sign a user into your app, you first get authentication credentials from the user. These credentials can be the user's email address and password, or an OAuth token from a federated identity provider. Then, you pass these credentials to the Firebase Authentication SDK. Our backend services will then verify those credentials and return a response to the client.

###  Firebase ID tokens ### 

Created by Firebase when a user signs in to an app. These tokens are signed JWTs that securely identify a user in a Firebase project. These tokens contain basic profile information for a user, including the user's ID string, which is unique to the Firebase project. Because the integrity of ID tokens can be verified, you can send them to a backend server to identify the currently signed-in user.
    
    firebase.auth().currentUser.getIdToken(/* forceRefresh */ true).then(function(idToken) {
      // Send token to your backend via HTTPS
      // ...
    }).catch(function(error) {
      // Handle error
    });

***

The primary way to identify a user is by their uid, a unique identifier for that user. 
        
     admin
       .auth()
       .getUser(uid)
       .then((userRecord) => {
         // See the UserRecord reference doc for the contents of userRecord.
         console.log(`Successfully fetched user data: ${userRecord.toJSON()}`);
       })
       .catch((error) => {
         console.log('Error fetching user data:', error);
       });

This method returns a UserRecord object for the user corresponding to the uid provided to the method.

***