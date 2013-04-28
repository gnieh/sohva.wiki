CouchDB has an API that allows clients to be notified about any change in near real-time.
Sohva is now able to register handlers that are called whenever a change occurs in a database.

The `Database` class has an `onChange` method which makes it possible for user to register a function that will be called each time a change is sent by the database. It takes the identifier of the changed document and (optionally) the document itself as parameter. If the document was deleted, the document parameter is `None`.

This is a pretty low-level API which involves working with the untyped Json documents 