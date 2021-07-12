To initialize firebase, we first need to pass in the configuration object from our project database
     firebase.initializeApp(firebaseConfig);
and grab a reference to firestore
     const db = firebase.firestore();`

After initializing Firebase, to save data to the cloud we need to enter the path to the document we want to add the data in and call set(), which takes in an object that represents the data we want to save in the document. If a document already exists, its contents will be replaced and if it doesn't, a new document will be created.
     const data = await resource(url);
     await db
       .collection('users')
       .doc('userID')
       .collection('Articles')
       .doc()
       .set(data);

To retrieve the contents of a document, we use the get() method on the document reference. We can retrieve and send an array of all the documents in a user's sub-collection of articles.
     const articles = await db
       .collection('users')
       .doc('userID')
       .collection('Articles');
     const data = await articles.get();
     const articlesArray = [];
     if (data.empty) {
       res.status(404).send('No articles found');
     } else {
       data.forEach((doc) => {
         const article = new Article(
           doc.id,
           doc.data().article,
           doc.data().url,
           doc.data().title,
           doc.data().addedAt,
           doc.data().isComplete
         );
         articlesArray.push(article);
       });
       res.send(articlesArray);
     }