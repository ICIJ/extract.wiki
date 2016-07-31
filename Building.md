To compile Extract you'll need the [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), Tesseract (in order to pass tests) and Maven.

If you're on a Mac, you can install Homebrew then run `brew install tesseract` and `brew install maven` in your terminal to install the latter.

After that it's a simple matter of running the following your terminal:

 - `git@github.com:ICIJ/extract.git` to clone the repository
 - `cd extract/`
 - `mvn install` or `mvn install -DskipTests` to build without running the tests

The executables are packaged using [Capsule](https://github.com/puniverse/capsule). Look in `target/` for the appropriate executable for your platform, called `extract-capsule.x`.

You can then link it into your global path so that it can be run easily from anywhere by calling `extract`. On Mac or Linux, this can be done easily by running `ln -s /full/path/to/extract/target/extract-capsule.x /usr/local/bin/extract`.