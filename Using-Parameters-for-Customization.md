# Using Parameters for Customization

You want to develop templates that can be used to provision multiple environment instances in **dev**, **test** and **production**. All of them will have to run on different hosts, use different resources, servers and services. Such differences can be accounted for by designing flexible templates that use variables which can be set as input parameters at the time of template application.

1. Open `templates/tutorial/template.yaml` in the text editor and modify `version:` to be `0.2` to denote the change we're making
2. Add new `changes:` list and add a note about introduction of input parameters

```` 
alias: tutorial
description: How to add parameters
version: 0.2
changes:
  - Added input parameters
Parameters Definition
````

>Parameters are optional but essential for designing flexible and reusable templates

1. Add `environments:` section with `default:` subsection where we can add our variables that can be controlled via input parameters
2. Add name and greeting variables as the following:

````
alias: tutorial
description: How to add parameters
version: 0.2
changes:
  - Added input parameters
   
environments:
  default:                     # global defaults defined here
    foo: bar                   # basic variable with default value
    name: ${}                  # required parameter, must be provided by the client
    greeting: "Hello ${name}!" # parameter value can reference other parameters
````
**Notes:**
1. To improve usability always try to provide sensible default values for defined variables. This way the user/client does not have to specify the value, unless he/she wants to overwrite the default. foo variable with default value bar is a example of that.  
2. Variable values can reference other variable values using `${otherVarName}`. Example of that is greeting variable using name.  
3. If the default value is not possible and you want the user to provide the value at the template execution time then the variable value must use special value of `${}`

## Applying Template with Parameters

Run `ant up` command again to re import and execute the template:
````
[user@linuxbox tutorial]$ ant up
...
 
BUILD FAILED
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:86: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:88: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:76: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:138: Job execution failed with 'ERROR' status: [SPMCOME0007] Un-handled internal server error. There are unresolved variables in the provided properties: [name, greeting] >> RuntimeException: There are unresolved variables in the provided properties: [name, greeting]
````

The error indicates the names of the variables that could not be resolved: both name and greeting. To resolve this problem you need to provide either both variable values or if you know that you really need to provide only name and the greeting default value will allow to resolve it using name, you can provide only name.

The input parameter values are specified as simple `name=value` pairs on in the `environment/default/env.properties`. Open the file add the following line

````
name=foo
````

Re execute the template and see the successful output.
````
[user@linuxbox tutorial]$ ant up
Buildfile: /home/user/Tutorial/tutorial/build.xml
 
apply:
       [cc] REST: POST http://linuxbox.user:8090/cce/templates/composite/apply/tutorial {includeHeaders=[false], properties=[id]}
       [cc] REST: GET http://linuxbox.user:8090/cce/jobmanager/jobs/84 {includeHeaders=[false]}
       [cc] 84  0   DONE    100 Applying template tutorial  Finished applying template tutorial.    DONE        http://linuxbox.user:8090/cce/diagnostics/logs/local/OSGI-CCE/default.log/full?includeHeaders=false&regex=.%2A%3FVLD28132806.%2A    ValidateCompositeTemplateJob:default.log    
       [cc] The expected values were successfully retrieved after 1 call within 1 second.
 
_jobresult:
       [cc] REST: GET http://linuxbox.user:8090/cce/jobmanager/jobs/84 {includeHeaders=[false], properties=[status]}
       [cc] REST: GET http://linuxbox.user:8090/cce/jobmanager/jobs/84 {includeHeaders=[false], properties=[statusAsString]}
 
BUILD SUCCESSFUL
Total time: 3 seconds
````

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far
````
[user@linuxbox tutorial]$ git checkout stage-02a -f
Switched to branch 'stage-02a'
````

## Environment Types

It is often makes sense to have different defaults for different environment types. An environment type is just a concepts that is easy to understand if you take **dev**, **test** and **production** environment types, but you can come up with different or other types of environments in your design. Command Central allows you to control variables definition and resolution based on specified environment type. This is how it works.

Open `templates/tutorial/template.yaml` in the editor and add additional `dev` and `test` environment types with new variables as shown below.
````
alias: tutorial
description: How to add parameters
version: 0.2
changes:
  - Added input parameters
   
environments:
  default:                     # global defaults
    foo: bar                   # basic variable with default value
    name: ${}                  # required parameter, must be provided by the client
    greeting: "Hello ${name}!" # parameter can reference other parameters
  dev:                         # parameters for environment.type=dev
    hello: Hi                  # new default value for existing parameter
    name: Developer            # default value for previously required parameter
  test:                        # parameters for environment.type=test
    hello: ${}                 # now hello parameter is required
    prev.name: Developer       # new optional parameter
    greeting: "Goodbye ${prev.name}, ${hello}, ${name}!!!" # different default
````

The input for providing variables is to put them into the `environment/default/env.properties` Edit the file and add the following line

````
#default
name=foo
 
#dev
#environment.type=dev
 
#test
#environment.type=test
#hello=foo
#name=bar
````

When no environment.type variable is present, its default value default will be taken. If you want to choose a separate environment, uncomment the respective `environment.type=*` line. Experiment with the different environment types and observe which variable will be resolved. 

Upload and trigger the template by running ant up. If the variables are not resolved correctly regarding the `environment.type`, the run will fail with a similar message.
````
[user@linuxbox tutorial]$ ant up
Buildfile: /home/user/Tutorial/tutorial/build.xml
 
BUILD FAILED
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:86: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:88: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:76: The following error occurred while executing this line:
/home/user/Tutorial/tutorial/antcc/lib/sagenv.xml:138: Job execution failed with 'ERROR' status: [SPMCOME0007] Un-handled internal server error. There are unresolved variables in the provided properties: [name, greeting, hello] >> RuntimeException: There are unresolved variables in the provided properties: [name, greeting, hello]
 
Total time: 3 seconds
````

Experiment with the different `environment.type` values and rerun the template with ant up. 


**NOTES**
1. Specialized environment type can overwrite defaults defined in default environment section
2. Specialized environment type can add new variables with default or no default values
3. All default section variables are still available for specialized environment type

_Refer to Command Central Documentation for more details on parameters resolution logic - http://documentation.softwareag.com/webmethods/wmsuites/wmsuite10-1/SysReqs_Installation_and_Upgrade/compendium/index.html#page/install-upgrade-webhelp%2Fre-composite_template_def_environments.html%23_

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far
````
[user@linuxbox tutorial]$ git checkout stage-02b -f
Switched to branch 'stage-02b'
````

## Environment Instance Configuration

Specifying parameters on the command line is useful only for development for quick testing, but generally you want to capture your environment instance configuration input parameters into another file that can be placed under version control, or generated from another system, etc.

Command Central allows specifying input parameters in a .properties file format and pass the properties file name as the input to the apply template command

1. Under the environment folder create a new subfolder called test1 and then an env.properties file inside. Copy the following lines of the `environment/default/env.properties` under the `environment.type=test`

````    
    #test
    environment.type=test
    hello=foo1
    name=bar1
````

2. Create a subfolder **test2** and another `env.properties` with the following content:
````
    #test
    environment.type=test
    hello=foo2
    name=bar2
````

3. Apply template to provision environment instances 'test1' and 'test2' using their instance configuration files:
````
    [user@linuxbox tutorial]$ ant up -Denv=test1
    ...
    BUILD SUCCESSFUL
    Total time: 3 seconds

    [user@linuxbox tutorial]$ ant up -Denv=test2
    ...
    BUILD SUCCESSFUL
    Total time: 3 seconds
````

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far

````
    [user@linuxbox tutorial]$ git checkout stage-02c -f
    Switched to branch 'stage-02c'
````

## Summary

Congratulations! You have successfully developed a template that supports customization via parameters for different environment types and defined couple of environment instance configurations.
