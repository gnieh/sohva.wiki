Sohva version 1.0.0 introduced some breaking changes in order to make the API more intuitive. They are listed below.

 - Sohva is now based on the [spray](http://spray.io/) client, which requires you to have:
   - a dependency to [Akka](http://akka.io/) (which is marked as provide by both spray and sohva),
   - an implicit [ActorSystem](http://doc.akka.io/api/akka/2.3.2/#akka.actor.ActorSystem) in scope when creating the `CouchClient`,
   - an implicit [Timeout](http://doc.akka.io/api/akka/2.3.2/#akka.util.Timeout) in scope when creating the `CouchClient`,
 - The asynchronous API (in `gnieh.sohva.async` package) does not return optional document when saving/patching. It returns the new document revision if change was saved, or an error if something went wrong,
 - On does not have to choose the view types when creating the view, but when querying it. This is e.g. necessary because types between reduced and non reduced views may differ. This means that instead of writing
```scala
val view = db.design("my-design").view[Key, Value, Doc]("my-view")
val res = view.query()
```
as you used to do, you now need to write
```scala
val view = db.design("my-design").view("my-view")
val res = view.query[Key, Value, Doc]()
```
 - Change streams are implemented with [RxScala](https://github.com/Netflix/RxJava/tree/master/language-adaptors/rxjava-scala) which requires to update to their pattern,