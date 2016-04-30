# How To Use Robot Framework Assistant plugin

# Table of Contents
1. [Project specific settings](Project_specific_settings)

# Project specific settings
It is possible to configure Robot Framework Assistant settings separately
for each
[Sublime project](http://docs.sublimetext.info/en/latest/file_management/file_management.html#projects).
The Robot Framework Assistant project specific settings must be always
placed inside of the [json](http://json.org/) object, which string is:
`robot_framework_assistant`. The `robot_framework_assistant` object
must contain other json objects, which are defined in the
[Robot.sublime-settings](https://github.com/andriyko/sublime-robot-framework-assistant/blob/master/Robot.sublime-settings)
file.

Example defining project specific settings for `robot_framework_workspace`
and `robot_framework_database_path` could look like this:

```
"robot_framework_assistant":
    {
        "robot_framework_workspace": "/path/to/workspace",
        "robot_framework_database_path": "/database/path/for/workspace"
    }
```

Please note that, if you want define project specific
`robot_framework_database_path`, then the folder should be unique
for each project. If it's not unique, then the database must be re-created
from scratch, example by `Robot Framework: Create Database` command,
each time when project is changed.
