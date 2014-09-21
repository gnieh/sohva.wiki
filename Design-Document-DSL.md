**This module is deprecated and is not maintained anymore after sohva 0.3**

From version 0.3 onward, Sohva has an experimental DSL for CouchDB design documents.
It allows you to write Scala code that is type-checked and translated to javascript at compile time. It relies on [js-scala](https://github.com/js-scala/js-scala), which in turn relies on [LMS](https://github.com/TiarkRompf/virtualization-lms-core), which uses [scala-virtualized](https://github.com/tiarkrompf/scala-virtualized/).

## Add Sohva DSL as Dependency
Because of its dependency on scala virtualized, projects using Sohva-DSL must also depend on the virtualized version of scala to be compiled. In sbt, you have to properly set the scala organization. For example:
```scala
scalaOrganization := "org.scala-lang.virtualized"

scalaVersion := "2.10.1"

libraryDependencies ++= "org.gnieh" %% "sohva-dsl" % "0.3-SNAPSHOT"
```
I would recommend you to have a separate project for the DSL, so that your entire project does not need to be compiled with scala virtualized (even though it should not modify the non virtualized parts).

Sohva DSL is currently compiled against scala 2.10 only.

## Getting Started with Sohva DSL

The key class for writing a typed-check CouchDB design document is `gnieh.sohva.dsl.JSDesign`.

Let's say you want to write a design document that allows users to compute some statistics. It has two views `number_of_books` that counts the number of documents of type book in the database, and another one `mean_price` that returns the mean price of all books in the database. Instead of directrly writing javascript code into strings (or copy/pasting it from futon where you had a chance to test the code...), you can use the DSL and write type-checked scala code.
All you need to do is to instantiate a new `JSDesign` object and `compile` it with our DSL compiler. The code looks like this:
```scala
import gnieh.sohva.dsl._

val design = new JSDesign {
  view("number_of_books")(new JSView[String, Int] {
    val map = function { (doc: Rep[Doc]) =>
      if(doc
      emit(doc._id, 1)
    }
    override val reduce = _sum // built-in sum reduce function for list of numerics
  })

  view("mean_price")(new JSView[Null, Float] {
    val map = function { (doc: Rep[Doc]) =>
      emit(null, dynamic(doc).price.as[Float])
    }

    override val reduce = function { (keys: Rep[List[(Null, String)]], values: Rep[List[Float]], rereduce: Rep[Boolean]) =>
      sum(values) / values.size
    }
  })
}
```

There is a similar way to implement other functions of a design (udapte validation function, filters, shows, lists, ...). Have a look at the [API documentation](http://sohva.gnieh.org/v0.3/)