# Availability
The pre-release is not available from the Sublime [Package central](https://packagecontrol.io) and if you want to try it, you must perform a manual installation of the pre-release. When the plugin is mature enough, the plan is that this will be rewrite for the [robot-framework-assistant](https://github.com/andriyko/sublime-robot-framework-assistant) plugin. This plugin is only for Sublime Text 3.

# Take backup
Because this is a rewrite, the current robot-framework-assistant plugin and this pre-release are not the same software and therefore the current release settings and configurations are not compatible. Take backup from the rf-assistant default and user specific settings. The Sublime [Unofficial documentation](http://docs.sublimetext.info/en/latest/basic_concepts.html#the-packages-directory) explains where the packages and user package directory can be located in different operating systems.

Take backup also from your Robot Framework data!

# Uninstall rf-assistant
Uninstall the current version of rf-assistant. If you did use the Package Control for installation, perform the `Remove Package` command from the `Package Control`plugin. Remember to remove all the robot-framework-assistant plugin user specific settings from the user package directory. Restart the Sublime and verify that errors are not seen. Also open the console, from: **View | Show Console** and make sure that errors are not seen. As last, open a Robot Framework resource or test suite file and verify that syntax highlight doesn't work. If you encounter any errors or the syntax highlight works, the uninstall was not successfully completed and you perform the uninstall manually. 

# Install the pre-release
Download the git repository as zip file and extract the zip file to temporary directory or use git to clone the repository to a directory. Copy the directory to the Sublime packages directory.

# Configure the pre-release 
The configuration is totally different from the previous release. Please read the [README.md](https://github.com/aaltat/sublime-robot-framework-assistant/blob/master/README.md) file for more details how to configure the plugin.
