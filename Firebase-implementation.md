To initialize firebase, we first need to pass in the configuration object from our project database. 
    firebase.initializeApp(firebaseConfig);

After initializing Firebase, to save data to the cloud we need to enter the path to which document we want to add the data in.
 // save to cloud, need to specify what odcument we want to add data in 

//firebase.firestore - grab reference to firestore

// call set on document reference, takes in object to represetn data we watnt to save in doc
// will replace if exsists, and create if it doesn't
// set function returns a promise, so have await there

// get returns a promise
// get takes in a document snapshot which is an object that represent ur document
// can find its id, read metadata about it, can grab what data it contains by calling .data() on it
// .get() returns a promise, so attach then callback on it which runs get get call is complete
// if snapshot exists, extract contents of that document as an object
