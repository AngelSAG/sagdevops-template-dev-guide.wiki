# Bootstrapping Managed Installations
## Before You Begin

The best way to bootstrap SPM installations is by using the Command Central bootstrap installer. This is the same installer used to bootstrap Command Central in the first place. To bootstrap a node, download a Command Central bootstrap installer for the appropriate version and target OS from the [Software AG Software Download Center on Empower](https://empower.softwareag.com/Products/DownloadProducts/sdc/default.asp) and copy it to `${CCE_HOME}/profiles/CCE/data/installers/` folder.

**NOTE:** The seed installer used to bootstrap Command Central itself is automatically saved and allows you to bootstrap remote installations of the same version and operating system as the Command Central server.

The Command Central bootstrap installer come with several advantages over auto generated SPM bootstrap installers:

* They do not require Java on the target system
* They come automatically with the latest fixes, including Java fixes
* They allow to change default Administrator password for the target SPM

_For Windows, we recommend that the bootstrap process is run manually with the respected bootstrap installer._

## Local Dev Installation Bootstrap

Let's start with local node bootstrap which is the easiest option with no dependencies and your bootstrapped Command Central has everything you need.

1. Open `templates/tutorial/template.yaml` in the text editor and modify `version:` to be `0.3` to denote the change we're making and a comment to the `changes:` list.
2. Managed installations, called nodes, are defined via `nodes:` section which you need to add first. Global defaults for any node property is defined under `default:/default:` section. Node specific properties can be customized using `default:/<nodeAlias>:` section. A boilerplate definition including conventional variable names is shown below
3. For nodes to be bootstrapped they have to be mapped to a layer. Layer is a set of run-times setup in the same way using the same set of inline templates. The layers are defined using `layers:` section and at least must have a unique alias, in our case management because we are defining management layer using SPMs
4. Layers are then mapped to the nodes using `provision:` section which maps each layer to the list of nodes it should be provisioned on. In our case we map management layer to a single `spm.alias` node.

This is how the template now looks like:
````
alias: tutorial
description: How to bootstrap local nodes
version: 0.3
changes:
  - 0.1 Initial draft
  - 0.2 Added input parameters
  - 0.3 Added local node bootstrap
   
environments:
  default:
    cc.installer: ${}                              # CC boostrap installer name
    install.dir:  ${}                              # SPM installation directory
    spm.port:     8192                             # SPM connection port
    spm.alias:    dev${spm.port}                   # SPM alias
 
 nodes:                                            # NODES definition
  default:                                         # defaults for any environment type
    default:                                       # default node definition
      port: ${spm.port}                            # SPM connection HTTP/S port
      secure: false                                # do not use SSL port
      bootstrapInfo:
        installDir: ${install.dir}                 # installation directory
        installer: ${cc.installer}                 # cc installer
     
    ${spm.alias}:                                  # definition for specific nodeAlias
      host: localhost                              # Use localhost
 
layers:                                            # LAYERS definition
  management:                                      # management layer with SPMs
 
provision:                                         # PROVISIONing mapping of layers to nodes
  default:                                         # default environment type
    management: ${spm.alias}                       # management layer is single node
````

Depending on your operating system you will need to use different `cc.installer` and `install.dir` values. Here are reasonable defaults that you need to specify in your `environment/default/env.proinstance` configuration file. Based on the current scenario comment out the unused variables.

````
# Defaults for windows
# Avoid using this for windows. Bootstrap the SPM using the installer manually and then just connect to it from the composite template
#cc.installer=
#install.dir=C\:\\Users\\${user.name}\\dev\\${spm.alias}
 
 
# Defaults for linux
#cc.installer=
#install.dir=/home/${user.name}/dev/${spm.alias}
 
 
# Defaults for mac
#cc.installer=
#install.dir=/Users/${user.name}/dev/${spm.alias}
````

Uncomment the section relevant to your target SPM node system and give a value to the `cc.installer` variable based on the what you've put int the `${CCE_HOME}/profiles/CCE/date/installers/`.


**Important**  
1. Make sure you use the `cc.installer` installer exists in the `${CCE_HOME}/profiles/CCE/data/installers/`. 
2. Make sure `install.dir` path is a folder that the user account that runs Command Central has write access and that this folder does not exist yet!
3. Make sure `spm.port` default value is unique and not used by any other local process, including CCE/SPM itself.

Re-import the template and apply it. The operation is synchronous and will follow the status of the job. Once it finished you'll see the status directly in the console output.

```bash
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
```

Alternatively you can monitor the installation progress using Web UI Jobs view.

## Summary

Congratulations! You've bootstrapped new empty **dev8192** installation on your local machine. The installation root is what you have specified in your **.properties** file as `install.dir` property value, e.g. `dev8192` folder under your user home directory.

If you have problems achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you will check out will overwrite them.

```bash
[user@linuxbox tutorial]$ git checkout stage-03 -f
Switched to branch 'stage-03'
```