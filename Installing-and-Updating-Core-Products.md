# Installing and Updating Core Products

Now that we have our management layer setup and updated with the latest fixes we can install core products and their fixes. The process is exactly the same, even simpler because SPM will not go down in the middle of the provisioning operations!

>1. If performance accessing the master empower repository is poor you _may_ setup mirror of image repository containing Integration Server and Universal Messaging products of latest version.
>2. If you use image repository make sure you created image **with all dependencies** for Integration Server and Universal Messaging

## Defining Layers and Templates
Let's add two more layers with products and fixes

1. Open `templates/tutorial/template.yaml` in the text editor
2. Add messaging and integration layer using is and um templates respectively
3. Add Integration Server and Universal Messaging product ids to the templates products list. To find out what product ids for each product you `sagcc` list repository products content `$REPO_NAME`. Note that it may take up to a minute for the listing to come back!
4. Add both layers to the provision section and map to the same spm.alias variable

The template looks like this:
````
alias: tutorial
description: How to install and update main products
version: 0.6
changes:
  - 0.1 Initial draft
  - 0.2 Added input parameters
  - 0.3 Added local node bootstrap
  - 0.4 Added products/plugins installation
  - 0.5 Added fix installation
  - 0.6 Added main products and fix installation
 
environments:
  default:
    install.dir:  ${}                              # SPM installation directory
    spm.port:     8192                             # SPM connection port
    spm.alias:    dev${spm.port}                   # SPM alias
    product.repo: ${}                              # Product repo          
    fix.repo:     ${}                              # Fixes repository
    spm.fixes:    ALL                              # Default list of fixes to install
    is.fixes:     ALL                              # Set of IS fixes
    um.fixes:     ALL                              # Set of UM fixes
 
layers:                                            # LAYERS definition
  management:                                      # management layer with SPMs
    productRepo: ${product.repo}                   # product repository for this layer
    fixRepo:     ${fix.repo}                       # fix repository for this layer
    templates:   [plugins]                         # templates to apply to this layer
  messaging:
    productRepo: ${product.repo}                   # product repository for this layer
    fixRepo:     ${fix.repo}                       # fix repository for this layer
    templates:   [um]                              # templates to apply to this layer
  integration:
    productRepo: ${product.repo}                   # product repository for this layer
    fixRepo:     ${fix.repo}                       # fix repository for this layer
    templates:   [is]                              # templates to apply to this layer
 
 
templates:                                         # TEMPLATES definition
  plugins:                                         # template alias
    products:                                      # product list to install
      ISspm:                                       # Platform Manager Plug-Ins / IS
      NUMspm:                                      # Platform Manager Plug-Ins / UM
    fixes: ${spm.fixes}                            # fixes to install
  is:                                              # template alias
    products:                                      # product list to install
      integrationServer:                           # Integration Server productId
    fixes: ${is.fixes}                             # fixes to install
  um:                                              # template alias
    products:                                      # product list to install
      NUMRealmServer:                              # Universal Messaging productId
    fixes: ${um.fixes}                             # fixes to install
 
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
    messaging:   ${spm.alias}                      # messaging layer is single node
    integration: ${spm.alias}                      # integration layer is single node
````

If you've completed the last stage you don't have to change anything in the `environment/default/env.properties`.

Re-import the template and apply as before
````
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
````

When template completes the requested products will show up under Products tab and fixes under Fixes tab in the Web UI

## Products and Fixes Ids

A list of IDs for the products that you want to install. You can list the product IDs using the `sagcc list repository products content` command or by selecting the Show ID Column check box when viewing the contents of a product repository in the web user interface.

A list of IDs for the fixes that you want to install. You can list the fix IDs using the `sagcc list repository fixes content` or by selecting the `Show Fix Name Column` check box when viewing the contents of a fix repository in the web user interface. If you set `fixes: ALL`, Command Central installs all fixes from the fix repository that are required for the products, which are available in the installation.

## Supported Products

Information whether a particular product can be installed via Command Central can be found in the Command Central Support-ability Matrix - http://documentation.softwareag.com/webmethods/wmsuites/wmsuite10-1/SysReqs_Installation_and_Upgrade/compendium/install-upgrade-webhelp/command_central_supported_features_matrix.pdf

**Important**  
1. Always double check the product ids for the release version you're using as it does change from release to release
2. Only webMethods 9.8+ products can be installed using Command Central composite templates and CLI.

## Experiment

Add one or more supported products to the **is**. For example an IS JDBC Adapter (jdbcAdapter)

## Summary

Congratulations! You've installed main products and applied fixes to them.

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.
````
[user@linuxbox tutorial]$ git checkout stage-06 -f
Switched to branch 'stage-06'
````
