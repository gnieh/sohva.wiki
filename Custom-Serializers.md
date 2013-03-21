From Sohva version 0.2 on, on has the possibility to add custom (de)serializers to a CouchDB client instance.
This is particularly handy in two major cases:

1. Add support for types that are not natively supported by the underlying Json framework (which is the powerful [lift-json framework](https://github.com/lift/lift/tree/master/framework/lift-base/lift-json/))
1. Handle (de)serialization differently based on the CouchDB version. For example for users and security documents, format of the object changed. So now Sohva should support all version of CouchDB!

To add your own serializer for some type `T`, one must implement `gnieh.sohva.CustomSerializer[T]` and given it to the Sohva client when it is instantiated:
```scala
val couch = new CouchClient(custom = List(MySerializer1, MySerializer2))
```