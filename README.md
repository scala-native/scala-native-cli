# scala-native-cli

> [!IMPORTANT]
> **This repository has moved and is archived.**
> The Scala Native command line interface is now developed in the main
> [scala-native/scala-native](https://github.com/scala-native/scala-native)
> repository, in the [`cli`](https://github.com/scala-native/scala-native/tree/main/cli) directory.
> Please open issues and pull requests there.

## What changed

* **Artifact coordinates are unchanged.** It is still published as
  `org.scala-native:scala-native-cli_<scala-binary-version>` with the same
  version as Scala Native. Tools such as [scala-cli](https://scala-cli.virtuslab.org)
  need no changes.
* **0.5.14 is the last version built from this repository.** Scala Native 0.5.15
  and later publish the CLI as part of the main Scala Native release.
* **Documentation** now lives in the Scala Native docs, see
  [Command line interface](https://github.com/scala-native/scala-native/blob/main/docs/user/cli.md).

## About

Command Line Interface for the Scala Native linker, meant for tools building on
Scala Native. For a friendlier experience, use the
[sbt plugin](https://scala-native.readthedocs.io/en/stable/user/sbt.html#minimal-sbt-project)
or [scala-cli](https://scala-cli.virtuslab.org).

* `scala-native-ld` links and optimises NIR into a native binary or library.
* `scala-native-p` prints the NIR of compiled classes.

Run `scala-native-ld --help` to list the options supported by a given version.
