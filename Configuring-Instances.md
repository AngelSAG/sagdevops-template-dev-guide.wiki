# Configuring Instances

The created instances have default out of the box configuration, other than ports and licenses that we provided. This is a good starting point, but you want to customize the configuration based on your application requirements.

>The best way to customize products configuration is to perform the necessary configuration on a **live runtime instance using CC Web UI** and capture it into the template.

Here is the generalized process which can be done using Command Central Web UI and CLI.

## General Process of Developing Configurations

1. Open Command Central Web UI
2. Open Configuration tab for this instance and examine available configurations
3. Create or update the configuration in the given category
4. Use **Export** button of the configuration to get the configuration in the YAML format
5. Add the configuration type, instance and data to the composite template runtime instance configuration
6. Cleanup and parameterize the configuration definition as necessary
7. Test by applying the template to another installation or instance
8. Use Command Central Web UI Configuration Compare view to confirm desired results
9. Repeat for all configurations

> Each product configuration support greatly depends on product SPM Plugin capabilities. Information about the supported configuration can be found in the [Command Central Supportability Matrix](http://documentation.softwareag.com/webmethods/wmsuites/wmsuite10-1/SysReqs_Installation_and_Upgrade/compendium/install-upgrade-webhelp/command_central_supported_features_matrix.pdf)

## Configuring Memory using Web UI

Let's configure Integration Server and Universal Messaging memory.

1. Ensure both Integration Server and Universal Messaging instances are running. If not, start them using CC Web UI and wait until they are both up and return ONLINE status.
2. Open Universal-Messaging-inst1 component, open Configuration tab, select Memory configuration. NOTE: if you don't see Memory configuration there, use browser refresh icon and/or refresh icon on the configuration screen.
3. Open memory configuration details by clicking on the first column. Click Edit button and change initial and maximum size to be lower than default ones. For example: 128, 512. After saving the configuration, click the Export button to get the configuration.
4. Include the exported configuration into the template for the given instance runtime component id, configuration type id and configuration instance id in the following form:
5. Replace values for memory configuration with variables that can be set at runtime
6. Repeat the same process for Integration Server instance memory configuration.

The final template with memory configuration for IS and UM instances looks like this:

```yaml
alias: tutorial
description: How to install and update main products
version: 0.8
changes:
  - 0.1 Initial draft
  - 0.2 Added input parameters
  - 0.3 Added local node bootstrap
  - 0.4 Added products/plugins installation
  - 0.5 Added fix installation
  - 0.6 Added main products and fix installation
  - 0.7 Added licenses and runtime instances
  - 0.8 Added configurations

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
    is.license.key: ${}                            # Alias for IS license key
    um.license.key: ${}                            # Alias for UM license key

    # configuration
    is.memory.init: 128
    is.memory.max:  512
    um.memory.init: 128
    um.memory.max:  512

layers:                                            # LAYERS definition
  default:                                         # default repos for all layers
    productRepo: ${repo.product}                   # product repository for this layer
    fixRepo:     ${repo.fix}                       # fix repository for this layer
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
    licenses:                                      # copy lincense from the license repository to a template location
         "IntegrationServer/config/licenseKey.xml": ${is.license.key}
    products:                                      # product list to install
      integrationServer:                           # Integration Server productId
        inst1:                                     # instance name to create or update
          primary.port:     5551
          diagnostic.port:  5552
          jmx.port:         5553
          license.file: IntegrationServer/config/licenseKey.xml
          configuration:
            OSGI-IS_inst1:
              COMMON-MEMORY:
                COMMON-MEMORY:
                  InitSize: '${is.memory.init}'
                  MaxSize: '${is.memory.max}'
    fixes: ${is.fixes}                             # fixes to install

  um:                                              # template alias
    licenses:                                      # copy lincense from the license repository to a template location
          "UniversalMessaging/server/templates/licence.xml": ${um.license.key}
    products:                                      # product list to install
      NUMRealmServer:                              # Universal Messaging productId
        inst1:                                     # instance name to create or update
          instance.port:    9001
          instance.ip:      localhost
          runtimeComponentId: Universal-Messaging-${instance.name}
          license.file: UniversalMessaging/server/templates/licence.xml
          configuration:
            Universal-Messaging-inst1:
              COMMON-MEMORY:
                COMMON-MEMORY:
                  InitSize: '${um.memory.init}'
                  MaxSize: '${um.memory.max}'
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

Go to the `environment/default/env.properties` and customize memory configurations for your environment.

```bash
# Defaults for windows
#cc.installer=
#install.dir=C\:\\Users\\${user.name}\\dev\\${spm.alias}
 
# Defaults for linux
#cc.installer=
#install.dir=/home/${user.name}/dev/${spm.alias}
 
# Defaults for mac
#cc.installer=
#install.dir=/Users/${user.name}/dev/${spm.alias}o

repo.product=
repo.fix=

is.license.key=
um.license.key=

# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
is.memory.init=128
is.memory.max=256
um.memory.init=512
um.memory.max=512

# temporary limitation to avoid fix validation.
skip.fix.dep.validation=true
```

Provide your own values for `*.memory.*` properties to test the configuration. For the all other settings - keep the configuration values from the previous stages.

## Testing Configuration

You can test configuration by re-applying the template to your current setup with different runtime values from the defaults in the template and from your current instance configuration. For example we can change memory settings just a bit from the default values in our template.

```bash
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
```

If you have not achieved the goals of this tutorial stage, use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.

```bash
[user@linuxbox tutorial]$ git checkout stage-08a
Switched to branch 'stage-08a'
```

## Experiment

Configure default Messaging IS_UM_CONNECTION alias with valid UM URL

**IMPORTANT:**

1. Property names that start with @ need to be quoted.
2. Property values that numbers, booleans or simple text do not have to be quoted

Add it to the template with parameterized UM server URL and other properties as needed.

```yaml
integrationServer-${instance.name}:      # runtimeComponentId
  COMMON-WMMESSAGING:                    # configurationTypeId
    COMMON-WMMESSAGING-IS_UM_CONNECTION: # configurationInstanceId
      Messaging:                         # configuration data
        "@alias": IS_UM_CONNECTION
        Description: Default UM connection"
        ClientPrefix: "IS_UM"
        ShareClientPrefix: "false"
        Enabled: true
        Provider:
          "@type": UM
          URL: "${is.um.url}"
          MaxRetryAttempts: 5
          RetryInterval: 30000
```

If you have not achieved the goals of this tutorial stage, use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.

```bash
[user@linuxbox tutorial]$ git checkout stage-08b
Switched to branch 'stage-08b'
```

## Test Strategies

There are different ways how you can test your template configuration implementation:

1. You can parameterize major aspects of the configuration and re-apply the template with different parameter values and verify the changes get applied successfully
2. You can delete configuration instances or even runtime instances and re-apply the template to create and configure them as designed
3. You can create new runtime instances and compare their configuration with your source instances.
4. You can provision new environments, for example Test, and compare Dev and Test `environments/installations/instances/configuration` using CC Web UI. This is the option we'll explore later.

## Summary

Congratulations! Now you know how to configure any runtime instance using supported configurations.
