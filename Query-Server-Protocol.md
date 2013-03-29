CouchDB allows people to work with data using the concept of design documents with map/reduce functions. On the server side, it works so that CouchDB delegates these computations to a so-called _Query Server_. By default, map/reduce functions are written in javascript and CouchDB has thus a default implementation running javascript code [also written in javascript](https://git-wip-us.apache.org/repos/asf?p=couchdb.git;a=tree;f=share/server).

Sohva makes it possible to write design code in Scala and thus implements a Scala Query Server. However there is no real documentation of the protocol used by CouchDB (the one [on the wiki](http://wiki.apache.org/couchdb/View_server) is far from comprehensive). This page aims to give a deeper insight in the view server protocol (based on the protocol in CouchDB 1.2.1, this may change in future versions) and how the reference implementation works.

This page is not specific to Sohva as it describes the protocol in a generic way!

Basic
-----

Commands are sent to the query server over standard input as Json arrays. The basic format of a command is
```json
[ "command", arg1, arg2, ... ]
```
The query server sends his answer back to CouchDB over the standard output

Working with Design Documents
-----------------------------

The first entities the query server deals with are design documents.
Commands concerning design documents start with `ddoc`.

 When a new design document is added, CouchDB sends a command to notify the view server, for example:
```json
[ 
  "ddoc",
  "new",
  "_design/test",
  {
    "_id": "_design/test",
    "_rev": "4-c32544c33102bd27ff2e9676c3a5058e",
    "language": "scala",
    "views": {
      "my": {
        "map": "def map(doc: String) = {}"
      }
    },
    "validate_doc_update":""
  }
]
```

The other possible actions are
* `lists`
* `shows`
* `filters`
* `views`
* `updates`
* `validate_doc_update`
and are sent in the following format:
```json
[
  "ddoc",
  "_design/test",
  [
    "lists",
    "path",
    "to",
    "function"
  ],
  arg1,
  arg2,
  ...
]
```
The path to the function is the path in the design document

A special case is `validate_doc_update` which has the form
```json
[
  "ddoc",
  "_design/test",
  [ "validate_doc_update" ],
  arg1,
  arg2,
  ...
]
```