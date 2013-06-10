From version 0.3 onward, Sohva has a a new framework that can be used to test applications using CouchDB to store data.

## Installation

a specific module is published to maven central repository. To use it in your tests, add the following to your build descriptor

```scala
// sbt
libraryDependencies ++= "org.gnieh" %% "sohva-testing" % "0.3"
```

```xml
<!-- maven -->
<dependency>
  <groupId>org.gnieh</groupId>
  <artifactId>sohva-testing_${scala.version}</artifactId>
  <version>0.3</version>
</dependency>
```

It is compiled against scala version `2.9.3` and `2.10`

## Using the Test Framework

### Unit Testing

There is a trait `gnieh.sohva.testing.CouchClientSupport` that can be mixed in with any [scalatest fixture trait](http://www.scalatest.org/user_guide/sharing_fixtures#withFixtureOneArgTest). For example:
```scala
import org.scalatest._

import gnieh.sohva._
import testing._

class TestCouch extends fixture.FlatSpec with CouchClientSupport[sync.CouchClient] with ShouldMatchers {

  def makeClient(configMap: Map[String, Any]) = new sync.CouchClient

  "requesting a UUID" should "return a single generated UUID" in { couch =>
    val uuid = couch._uuid
    
    uuid should not be(null)
  }

}
```
the couch client is created before each test case and stopped after each test case. Thus a new instance must be returned each time the `makeClient` method is called. More details are in the [API documentation](http://sohva.gnieh.org/v0.3).

### CouchDB Server
This module also provides a way to start/stop your own CouchDB instance with its own configuration. See the [API documentation](http://sohva.gnieh.org/v0.3/#gnieh.sohva.testing.CouchInstance) for more details