CouchDB exposes an API that allows clients to be notified about any change in near real-time.
Sohva is now able to register handlers that are called whenever a change occurs in a database.

The `Database` class has a `changes` method that returns a `ChangeStream`. This method takes an optional filter name, so that one can use the filter mechanism of CouchDB to get only relevant changes.

The `ChangeStream` class is the base class to register new handlers to and unregister handlers from this change stream. Using the `foreach` method, one can subscribe to the changes and get notified about them. Always remember that theses handlers are called synchronously, so if any blocking task is performed in one handler, one should take care to execute it asynchronously.

When a document is added or modified in the database, the handler gets its identifier together with the new document as raw Json object. When the document was deleted, only the identifier is passed to the handler.

This is a pretty low-level API which involves working with the untyped Json documents 