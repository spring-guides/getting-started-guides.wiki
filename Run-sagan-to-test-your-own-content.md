To write your own guide, it's handy to test out your changes locally.

1. `git clone git@github.com:spring-io/sagan.git`
1. `cd sagan`
1. [Edit Sagan's configuration](https://github.com/spring-guides/getting-started-guides/wiki/Testing-edits-to-your-guide-and-macros) to use your `gs-` repository.
1. `./gradlew clean :sagan-renderer:bootRun`
1. `./gradlew clean :sagan-site:bootRun`
1. Visit http://localhost:8080/guides

This process will check out and run the sagan app on your local machine.

> **NOTE:** You must have Java 8 to do so

Any projects in your own GitHub space that start with "gs-*" will be listed underneath the guides. Certain caching features may be in place, so sometimes, it's easier to shut down and re-start the app the see your edits.

Also be advised, that to make edits to your guide, you MUST push them to your GitHub space. When your guide appears sufficiently edited, continue with the submission process.