# Environment preparation
In order to start you will need:

* IntelliJ IDEA (Community edition is fine)
* UI Designer plugin for Idea
* Setup platform SDK according to [IntelliJ SDK DevGuide/Setting Up a Development Environment](http://www.jetbrains.org/intellij/sdk/docs/basics/getting_started/setting_up_environment.html)

# Plugin development (without maven)
1. Checkout code from plugin repository using Idea
2. Project should be already configured what could be missing is (all in project structure)
  * Project SDK for plugin probably needs changing. Choose one you've configured during environment preparation
  * In libraries panel, add jars for all libraries which are missing
3. Create Run configuration of type Plugin
  * as JRE set IntelliJ IDEA 
  * Use classpath of module _jenkins-control-plugin_

Once this is all done, you should be able to run the plugin.

# Building plugin
1. Update information in _src/main/resources/META-INF/plugin.xml_
2. In menu select _Build/Prepare plugin for deployment_
3. Balloon popup should appear with information where zip archive for distribution was saved.