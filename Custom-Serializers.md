From Sohva version 0.2 on, on has the possibility to add custom (de)serializers to a CouchDB client instance.
This is particularly handy in two major cases:

1. Add support for types that are not natively supported by the underlying Json framework (which is the powerful [lift-json framework](https://github.com/lift/lift/tree/master/framework/lift-base/lift-json/))
1. Handle (de)serialization differently based on the CouchDB version. For example for users and security documents, the format of the object changed. So now Sohva should support all versions of CouchDB!

To add his own serializer for some type `T`, one must implement `gnieh.sohva.SohvaSerializer[T]` and give it to the Sohva client when it is instantiated:
```scala
val couch = new CouchClient(custom = List(MySerializer1, MySerializer2))
```
Partial Deserializing
---------------------

As sohva relies on lift-json for Json (de)serialization it is quite easy to have some documents being partially deserialized.

E.g. if you have a document type `Test` with a `data` field that can be of any type depending on the document but also a `count` field that is known to be an integer, and you want to keep this dynamism in your scala code, you can write the `Test` class as follows:
```scala
import net.liftweb.json._
import gnieh.sohva._

case class Test(_id: String, count: Int, data: JValue) extends IdRev
```

`JValue` is the common ancestor to all json values in lift-json.