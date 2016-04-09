#Environment preparation
In order to start you will need:

* IntelliJ Idea (Community is fine)
* UI Designer plugin for Idea
* Setup platform SDK according to [IntelliJ SDK DevGuide/Setting Up a Development Environment](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started/setting_up_environment.html)

#Plugin development (without maven)
1. Checkout code from plugin repository using Idea
2. Project should be already configured what could be missing is (all in project structure)
* Project SDK for plugin probably needs changing. Choose one you've configured during environment preparation
* In libraries panel, add jars for all libraries which are missing

After doing so all should be ready to run the plugin.
