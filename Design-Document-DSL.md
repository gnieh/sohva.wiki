From version 0.3 onward, Sohva has an experimental DSL for CouchDB design documents.
It allows you to write Scala code that is type-checked and translated to javascript. It relies on [js-scala](https://github.com/js-scala/js-scala), which in turn relies on [LMS](https://github.com/TiarkRompf/virtualization-lms-core), which is based on [scala-virtualized](https://github.com/tiarkrompf/scala-virtualized/).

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

**TBD**