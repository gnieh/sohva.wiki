## Introduction

When one wants to save a document in a couchdb instance, the revision identifier of the document to save is used to determine whether this is the most recent version. If the revision from the document to save defers from the one stored in the database instance, a conflict happens and the document is not save into the database.

Usually one has to resolve the conflict by hand and retry to save the document, hoping that nobody else changed the document during resolving. Repeat this until saving works.

The conflict resolution process may be tedious and implement it in each client application.

Sohva proposes a way to manage conflict itself so that client code does not have to do.

The conflict resolution algorithm is quite simple but should be OK for most of the conflicts encountered. It should be quite good if the following invariants are respected:
* most of the modifications in json objects are value changes, not field additions/deletions
* most of the modifications in json arrays are either value changes, deleted indexes or value appended to the array
* updates are not to frequent on one given document

## Algorithm

At the beginning the conflict resolver is given some retry credit which is the amount of times to retry to save to save before failing. According a credit of `-1` gives infinite credit to retry.

So, there was a potential conflict to resolve:

1. Retrieve the base document from the couchdb instance (the one with the revision known by the client)
1. Retrieve the most recent document from the couchdb instance
1. Compute the diff between the base document and the last version
1. Compute the diff between the base document and the version to save
1. See how these diffs diverges
  * which parts changed in neither of them
  * which parts changed in one and not both
  * which parts changed in both
1. Create the new document as follows:
  * parts that remain unchanged in both document are kept
  * parts that change in only one document are changed in the resulting document
  * parts that change in both documents are taken from the client document (so the client always wins, and represents logically the most recent version)

As you can see, this is pretty much a standard three-way merge except that conflicts are resolved by always taking the client version.

This process is repeated until either
* the document could be saved
* the credit is completely used, in which case a `ConflictException` is raised