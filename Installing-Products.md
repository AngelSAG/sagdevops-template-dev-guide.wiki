# Installing Products

After we have a empty managed installation online we can start installing products on top. We will start with customizing SPM itself by installing specific products and plugins first.

## Repositories

For the next could of stages we will be using the empower master product and fix repositories. Please see Master repository setup for details and create a master product and master fix repositories.

## Install SPM Plugins

Normally, this is done automatically when you using the older version of the bootstrap installer(<9.9) SPM but in the tutorial we will use a newer version that bootstraps minimal SPM with no plug-ins.

To install products we need define an inline template and add this template to the list of templates to apply for our management layer.

1. Edit `templates/tutorial/template.yaml` and add new  `templates:` section with a template alias called plugins which has `products:` section.
2. Then add or or more products to the install set by listing each product by its `productId` as a property of `products:`. For example we want to install Update Manger product (productId = SUM) and Platform Manager Plug-Ins for Integration Server (productId = ISspm) and Universal Messaging (NUMspm).
3. Register a product repository in empower. To find out what product ids are available for installation in our source repository use 

````
[user@linuxbox tutorial]$ sagcc list repository products content $EMPOWER_PRODUCT_REPO_NAME
````
    
To find out which SPM plung-ins are available in your repository use

````
[user@linuxbox tutorial]$ sagcc list repository products content $EMPOWER_PRODUCT_REPO_NAME | grep spm
````

This empower repository will be used as source to install the products from.

````
The template now looks like this:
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

Go to the `environments/default/env.properties` and add a `product.repo=` parameter. Make sure it points to the repository you just defined. The empower product repository contains binaries for all operation systems. If using mirror repository it makes sense to have a separate one for each and every OS.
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


Re import the template and apply the template using the known `antcc` command
````
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
````
 


>Installing SPM plug-ins normally restarts SPM which depending on the Command Central version may return ERROR status of the child template application job as on the below screenshot. The shutdown is expected and is automatically handled by Command Central with a subsequent wait and retry. Future version of Command Central may be able to handle it without reporting ERROR status at all. 

## Summary

Congratulations! You have installed new product on your dev8192 node. The installed products were specified by using the template section.

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.

````
[user@linuxbox tutorial]$ git checkout stage-04 -f
Switched to branch 'stage-04'
````
