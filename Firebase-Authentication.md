The primary way to identify a user is by their uid, a unique identifier for that user. 

> > > > admin
> > > >   .auth()
> > > >   .getUser(uid)
> > > >   .then((userRecord) => {
> > > >     // See the UserRecord reference doc for the contents of userRecord.
> > > >     console.log(`Successfully fetched user data: ${userRecord.toJSON()}`);
> > > >   })
> > > >   .catch((error) => {
> > > >     console.log('Error fetching user data:', error);
> > > >   });
***
