# Hello World - Basic Development Life Cycle
_The core of composite template is textual definition of the target environment or one of its parts._

1. The template definition uses custom DSL and supports YAML format only.
2. The template may reference other textual and binary files which can be placed in the `templates/tutorial/` folder along with the `template.yaml` file and will be uploaded onto the server. Good examples of those are jar files.

## Template YAML

1. Go to the `templates/tutorial/` and edit the `template.yaml` file
2. Each template MUST have unique identifier, alias, within Command Central templates list. The alias can only have alpha-numeric characters, underscores, dashes and dots.
3. Description is option but always useful. **Should** be short
4. Version is optional but also useful

Enter the following initial version of the template.

````
alias: tutorial
description: Hello Command Central DevOps World!
version: 0.1
````

_Complete template DSL can be found in http://documentation.softwareag.com/webmethods/wmsuites/wmsuite10-1/SysReqs_Installation_and_Upgrade/compendium/index.html#page/install-upgrade-webhelp%2Fruntime_template_reference.html%23_


Apply the template by running the `ant up` command

````
[user@linuxbox tutorial]$ ant up
 
...
 
BUILD SUCCESSFUL
 
Total time: N seconds
````

The `ant up` command builds the template archive `build/templates/tutorial.zip`, then imports it into Command Central, overwriting any previous version of the template, validates input parameters and the runs the template. Then it monitors the execution of the created job and reports its status as the jobs runs. If the template job fails, the command fails with Build Failed error message, otherwise `BUILD SUCCESSFUL` message is displayed.

You can check Command Central default log by running ant log command
````
[user@linuxbox tutorial]$ ant log
 
TODO...
 
BUILD SUCCESSFUL
````

## Experiment

Make a minor change to the template. For example add `!!!` to the description property `description: Hello Command Central DevOps World !!!`

Run `ant up`

## Summary

Congratulations! You have completed basic composite template development life cycle.
 
To fast forward your project to the end of this step execute the following command:
````
[user@linuxbox tutorial]$ git checkout stage-01 -f
Switched to branch 'stage-01'
````
