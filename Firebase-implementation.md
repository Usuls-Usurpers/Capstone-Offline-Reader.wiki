To initialize firebase, we first need to pass in the configuration object from our project database. 
`firebase.initializeApp(firebaseConfig);`

After initializing Firebase, to save data to the cloud we need to enter the path to which document we want to add the data in.
This can be done with either 

`const docRef = firestore.doc('users/vickie@mail.com');`
or 
`const docRef = firestore.collection('users').doc('vickie@mail.com');`

The following code automatically updates our database and gets our data in real time.
The onSnapshot() event listener fires the first time its called and creates a document snapshot with the current contents of the document. Then, anytime the data changes, another call updates the snapshot.
We can extract the content that the document contains by calling .data(), which will return the data as an object.

getRealtimeUpdates = function () {
  docRef.onSnapshot(function (doc) {
    if (doc && doc.exists) {
      const myData = doc.data();
      outputHeader.innerText =
        'User: ' +
        myData.email +
        ' ' +
        myData.firstName +
        ' ' +
        myData.lastName;
    }
  });
};
getRealtimeUpdates();
