Now that we have our management layer setup and updated with the latest fixes we can install core products and their fixes. The process is exactly the same.

## Defining Layers and Templates

Let's add two more layers of products and fixes.

1. Open `templates/tutorial/template.yaml` in the text editor
2. Add `messaging` and `integration` layers using `um` and `is` templates respectively
3. Add Integration Server and Universal Messaging product IDs to the templates' `products:` list. 

> To find out product IDs, open Command Central Web UI and select Repositories. On the Products tab, select the repository you will be using (e.g. products-10.1). Select the OS you are using from the drop-down list and check 'Show ID column' using the gear menu. For example, the ID for IS is `integrationServer` and the ID for UM is `NUMRealmServer`. 

You can also use these commands to find out the IDs:
```bash
sagcc get repository products content products-10.1 | grep "Integration Server | Server"
sagcc get repository products content products-10.1 | grep "Universal Messaging | Realm Server"
```

4. Add both layers to the `provision` section and map to the same spm.alias variable

The template should look like this:

```yaml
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
    repo.product: ${}                              # Product repo
    repo.fix:     ${}                              # Fixes repository
    spm.fixes:    ALL                              # Default list of fixes to install
    is.fixes:     ALL                              # Set of IS fixes
    um.fixes:     ALL                              # Set of UM fixes

layers:                                            # LAYERS definition
  default:                                         # defaults
    productRepo: ${repo.product}                   # product repository for all layers 
    fixRepo:     ${repo.fix}                       # fix repository for all layers
  management:                                      # management layer with SPMs
    templates:   [plugins]                         # templates to apply to this layer
  messaging:
    templates:   [um]                              # templates to apply to this layer
  integration:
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
    management:  ${spm.alias}                      # management layer is single node
    messaging:   ${spm.alias}                      # messaging layer is single node
    integration: ${spm.alias}                      # integration layer is single node
```

You don't have to change anything in the `environment/default/env.properties`.

Apply the template:

```bash
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
```

When the template completes, the target installation (e.g. dev8192) will now contain the requested (& dependent) products and the product fixes. You can view these in the target installation (tab) within the Command Central Web UI (Products tab and Fixes tab).

## Product and Fix Ids

You can list the product IDs using the `sagcc list repository products content _repo_name_` command or by selecting the `Show ID Column` checkbox when viewing the contents of a product repository in the Web UI.

> To find out if a particular product installation is supported see [Command Central Supportability Matrix](https://documentation.softwareag.com/webmethods/wmsuites/Command_Central_Supported_Features_Matrix.pdf)

You can list the fix IDs using the `sagcc list repository fixes content _repo_name_` or by selecting the `Show Fix Name Column` checkbox when viewing the contents of a fix repository in the Command Central Web UI. If you set `fixes: ALL` in the template, Command Central installs all fixes from the fix repository that are applicable to the currently installed products.

**IMPORTANT:**

1. Always double check the product IDs for the release version you're using as they sometimes change from release to release.
2. Only webMethods 9.8+ products can be installed using Command Central composite templates and CLI. Older releases are not supported.

## Experiment

Add one or more supported products to the `is` template. For example, add IS JDBC Adapter (jdbcAdapter)

## Summary

Congratulations! You've installed two of the DBP core products, Integration Server and Universal Messaging AND fixes were applied for these products..

If you have not achieved the goals of this tutorial stage, use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.

```bash
[user@linuxbox tutorial]$ git checkout stage-06 -f
Switched to branch 'stage-06'
```
