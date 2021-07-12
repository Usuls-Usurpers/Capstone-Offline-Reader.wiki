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

In some cases you will have a user's email instead of their uid.

     admin
       .auth()
       .getUserByEmail(email)
       .then((userRecord) => {
         // See the UserRecord reference doc for the contents of userRecord.
         console.log(`Successfully fetched user data: ${userRecord.toJSON()}`);
       })
       .catch((error) => {
         console.log('Error fetching user data:', error);
       });