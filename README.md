# scalda

A Scala library for [Alda](https://github.com/alda-lang/alda).

## Quick start

Use **JDK 21** and [sbt](https://www.scala-sbt.org/download/). JDK 21 was
verified on Ubuntu for the build and example below, so you don't need JDK 22
to try them. [CI](.github/workflows/ci.yml) uses Temurin 23.

With Git installed, run these commands in a terminal. sbt downloads the
project's Scala version and dependencies on the first run.

```sh
git clone https://github.com/mcanlas/scalda.git
cd scalda
sbt compile
sbt console
```

At the `scala>` prompt, enter these lines one at a time to parse an Alda
instrument label. This example needs no Alda installation or audio player.

```scala
import atto.Atto.*
import com.htmlism.scalda.parser.ScoreParser
ScoreParser.instrumentLabel.parseOnly("piano:").option
```

The result is `Some("piano")`. The parser consumes the colon and returns
the instrument name. Type `:quit` to leave the console.
