# Installing Products

After we have an empty managed installation online we can start installing products on top. We will start with customizing SPM itself by installing specific product plugins first. Normally, product SPM plugins are installed automatically when a parent product is installed, but for this tutorial we'll do it explicitly.

## Repositories

To install products and fixes we will be using the Empower master product and fix repositories.
Please see [Master repository setup](http://documentation.softwareag.com/webmethods/wmsuites/wmsuite10-1/SysReqs_Installation_and_Upgrade/compendium/install-upgrade-webhelp/ta-connect_to_sag_repos.html#) for details.

## Install Product SPM Plugins

To install product plugins we need to define plugins template and apply for our management layer.

1. Edit `templates/tutorial/template.yaml` and add new `templates:` section with a template alias called plugins which has `products:` section.
2. Then add one or more product plugin ids to the `products:` section. To find out product ids use Command Central Web UI Repositories view. Alternatively, you can use `sagcc` command:

```bash
[user@linuxbox tutorial]$ sagcc list repository products content $MASTER_REPO | grep spm
```

This Empower repository will be used as source to install the products from.

The template now looks like this:

````
alias: tutorial
description: How to bootstrap local nodes
version: 0.4
changes:
  - 0.1 Initial draft
  - 0.2 Added input parameters
  - 0.3 Added local node bootstrap
  - 0.4 Added products/plugins installation
 
environments:
  default:
    install.dir:  ${}                              # SPM installation directory
    spm.port:     8192                             # SPM connection port
    spm.alias:    dev${spm.port}                   # SPM alias
    product.repo: ${}                              # default product repo
 
layers:                                            # LAYERS definition
  management:                                      # management layer with SPMs
    productRepo: ${product.repo}                   # product repository for this layer
    templates:   [plugins]                         # templates to apply to this layer
 
templates:                                         # TEMPLATES definition
  plugins:                                         # template alias
    products:                                      # product list to install
      ISspm:                                       # Platform Manager Plug-Ins / IS
      NUMspm:                                      # Platform Manager Plug-Ins / UM
 
nodes:                                             # NODES definition
 default:                                          # defaults for any environment type
   default:                                        # default node definition
     port: ${spm.port}                             # SPM connection HTTP/S port
     secure: false                                 # do not use SSL port
     bootstrapInfo:
       installDir: ${install.dir}                  # installation directory
       installer:  ${cc.installer}                 # cc installer that can be found in cc_home/profiles/CCE/data/installers    
 
   ${spm.alias}:                                   # definition for specific nodeAlias
     host: localhost                               # Use localhost
 
 
provision:                                         # PROVISIONing mapping of layers to nodes
  default:                                         # default environment type
    management: ${spm.alias}                       # management layer is single node
````

Go to the `environments/default/env.properties` and add a `product.repo=` parameter. Make sure it points to the repository you just defined. The Empower product repository contains binaries for all operating systems. If using a mirror repository make sure it includes
binaries for your target OS.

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
 
product.repo=
````

Use the values you used in your previous steps to bootstrap the nodes. Use alias of the newly created `$MASTER_REPO` for value of `product.repo`

Apply the template:

```bash
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
```

## Summary

Congratulations! You have installed new product on your dev8192 node. The installed products were specified by using the template section.

If you have problems achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you check out will overwrite them.

```bash
[user@linuxbox tutorial]$ git checkout stage-04 -f
Switched to branch 'stage-04'
```
