# End-2-End Remote Test Environment Setup
So far our development was done against a local dev installation. This is recommended method because it is the simplest to get started. Once you get more comfortable you can perform the same development process against a remote host.
Let's test our template on a remote host which will represent our Test environment.

## Repositories

We installed Command Central on a local box with access to the internet for easy access to all required products and fixes.

If the target remote host does not have access to the Internet, but if it has access to our Command Central, setup mirror product and fix repositories. Please see how to create mirror repositories 

## Enable Remote Bootstrap
To allow remote bootstrap extend the template by providing additional configuration for nodes:/default:/default: section with the use of typical variables for remote system SSH connection:

````
environments:
  default:
    ### Remote system configuration
    os.username:  ${}                       # remote machine SSH username
    os.password:  ${}                       # remote machine SSH password
    os.auth.method: PASSWORD                # remote machine authentication method
                                            # PASSWORD,INTERACTIVE,CERTIFICATE
    os.port:      22                        # remote machine SSH default
    spm.secure: false
 
nodes:
  default:
    default:
      port: ${spm.port}
      secure: ${spm.secure}
      bootstrapInfo:
        installDir: ${install.dir}
        installer: ${cc.installer}          # cc installer that can be found in cc_home/profiles/CCE/data/installers. Specific for each OS.
        port: ${os.port}                    # remote host SSH port
        credentials:                        # remote host credentials
          userName: ${os.username}          # remote host SSH username
          password: ${os.password}          # remote host SSH password
          authenticationMethod: ${os.auth.method} # auth method
````

>If you get into problems, check out troubleshooting section in the Bootstrap Tutorial 

## Map Layers to Remote Host
All our current layers are mapped to the same `spm.alias` installation which is explicitly assigned to localhost. To allow layers provisioning onto any remote host we need to add new mapping to the provision section and map the layers to a host name. Normally this is done by introducing server `environment.type` and a variable like spm.host.

````
environments:
  server:                                              # new environment type
    spm.host: ${}                                      # remote host to provision to
    is.um.url: "nsp://${spm.host}:${um.instance.port}" # proper UM URL
 
 
provision:
  default:                                         # default environment type
    management:  ${spm.alias}                      # management layer
    messaging:   ${spm.alias}                      # messaging layer
    integration: ${spm.alias}                      # integration layer
  server:                                          ### new environment type
    management:  ${spm.host}                       # management layer
    messaging:   ${spm.host}                       # messaging layer
    integration: ${spm.host}                       # integration layer
````

The complete template now looks like this:
````
alias: tutorial
description: How to install and update main products
version: 0.9
changes:
  - 0.1 Initial draft
  - 0.2 Added input parameters
  - 0.3 Added local node bootstrap
  - 0.4 Added products/plugins installation
  - 0.5 Added fix installation
  - 0.6 Added main products and fix installation
  - 0.7 Added licenses and runtime instances
  - 0.8 Added configurations
  - 0.9 Added remote server environment support
    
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
    is.license.key.alias: ${}                      # Alias for IS license key
    um.license.key.alias: ${}                      # Alias for UM license key  
 
    #configuration
    is.memory.init:   ${}
    is.memory.max:    ${}
    um.memory.init:   ${}
    um.memory.max:    ${}
    um.memory.direct: ${}
 
 
    um.instance.port: 9001
    is.um.url: "nsp://localhost:${um.instance.port}" # proper UM URL
 
    spm.secure: false                        # disable SPM SSL connection by default
    os.username:  ${}                        # remote machine SSH username
    os.password:  ${}                        # remote machine SSH password
    os.auth.method: PASSWORD                 # remote machine auth method
                                             # PASSWORD,INTERACTIVE,CERTIFICATE
    os.port:      22                         # remote machine SSH port - default value
     
  server:
    spm.host: ${}
    is.um.url: "nsp://${spm.host}:${um.instance.port}" # proper UM URL
 
 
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
    licenses:                                      # copy lincense from the license repository to a template location
         "IntegrationServer/config/licenseKey.xml": ${is.license.key.alias}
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
            integrationServer-${instance.name}:    # runtimeComponentId
              COMMON-WMMESSAGING:                  # configurationTypeId
                COMMON-WMMESSAGING-IS_UM_CONNECTION: # configurationInstanceId
                  Messaging:                       # configuration data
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
 
    fixes: ${is.fixes}                             # fixes to install
  um:                                              # template alias
    licenses:                                      # copy lincense from the license repository to a template location
          "UniversalMessaging/server/templates/licence.xml": ${um.license.key.alias}    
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
                  ExtendedProperties:
                    Property:
                    - '@name': -XX:MaxDirectMemorySize
                      $: ${um.memory.direct}
    fixes: ${um.fixes}                             # fixes to install
 
nodes:                                             # NODES definition
 default:                                          # defaults for any environment type
   default:                                        # default node definition
     port: ${spm.port}                             # SPM connection HTTP/S port
     secure: ${spm.secure}                         # to enable SSL port
     bootstrapInfo:
       installDir: ${install.dir}                  # installation directory
       installer:  ${cc.installer}                 # cc installer that can be found in cc_home/profiles/CCE/data/installers. Specific for each OS.   
       credentials:                                # remote host credentials
          userName: ${os.username}                 # remote host SSH username
          password: ${os.password}                 # remote host SSH password
          authenticationMethod: ${os.auth.method}  # auth method
 
   ${spm.alias}:                                   # definition for specific nodeAlias
     host: localhost                               # Use localhost
 
 
provision:                                         # PROVISIONing mapping of layers to nodes
  default:                                         # default environment type
    management:  ${spm.alias}                      # management layer is single node
    messaging:   ${spm.alias}                      # messaging layer is single node
    integration: ${spm.alias}                      # integration layer is single node
  server:                                          # default environment type
    management:  ${spm.host}                       # management layer is single node
    messaging:   ${spm.host}                       # messaging layer is single node
    integration: ${spm.host}                       # integration layer is single node
````  

 
## Remote Environment Instance Configuration
Modify the `environment/default/env.templates` to contain the settings for the remote machine. You _must_ modify the setting with your own values.
````
# Defaults for windows
#cc.installer=
#install.dir=C\:\\Users\\${user.name}\\${environment.type}\\${spm.alias}
 
# Defaults for linux
#cc.installer=
#install.dir=/home/${user.name}/${environment.type}/${spm.alias}
 
 
# Defaults for mac
#cc.installer=
#install.dir=/Users/${user.name}/${environment.type}/${spm.alias}
 
 
product.repo=
fix.repo=
 
is.license.key.alias=
um.license.key.alias=
 
#dev/default configurations settings
# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
#is.memory.init=128
#is.memory.max=256
#um.memory.init=512
#um.memory.max=512
#um.memory.direct=1G
 
#bootstrap server
environment.type=server
spm.host=
spm.port=
os.username=
os.password=
# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
is.memory.init=128
is.memory.max=256
um.memory.init=512
um.memory.max=512
um.memory.direct=1G
 
#skip fix validation util it gets resolved
skip.fix.dep.validation=true
````  

The configuration have been copied again and are under a `environment.type=server` serction. You may split them into a separate `env.properties` file as shown in git `stage-02c`.

>You _may_ simulate remote node setup over SSH if you box is SSH enabled, for example Linux or OS X of Windows with OpenSSH. In this case just use set spm.host as your machine hostname, but NOT localhost as it is reserved for local bootstraps.

## Provision Single Host Environment

Reimport the template and apply it using your environment instance configuration file
````
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
````

The result would look like this




If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.
````
[user@linuxbox tutorial]$ git checkout stage-09a
Switched to branch 'stage-09a'
````

# Provision Multi-Host Environment

Typically multi-host environment is a clustered environment. To keep this tutorial simple, we'll not setup a real cluster, but modify our template slightly to provision the environment in the following way:

1. Management layer: three remote hosts to host environment
2. Messaging layer: one of the three above hosts
3. Integration layer: two other hosts

Let's call this environment type cluster and modifying provision map to the above layout
````
environments:
  cluster:         ### new environment type
    spm.hosts: ${}   # one or more hosts for the environment
    is.hosts: ${}    # one or more hosts defined as [host1,host2]
    um.host: ${}     # one host
    is.um.url: "nsp://${um.host}:${um.instance.port}" # proper UM URL
 
 
provision:
  cluster:                                       ### new environment type
    management:  ${spm.hosts}                      # management layer
    messaging:   ${um.host}                        # messaging layer
    integration: ${is.hosts}                       # integration layer
````

Edit the `environment/default/env.template` file to include the following `environment.type=cluster` section. You can also use the technique shown in `stage-02c` to extract the cluster configuration in a separate section.
````
# Defaults for windows
#cc.installer=
#install.dir=C\:\\Users\\${user.name}\\${environment.type}\\${spm.alias}
 
# Defaults for linux
#cc.installer=
#install.dir=/home/${user.name}/${environment.type}/${spm.alias}
 
# Defaults for mac
#cc.installer=
#install.dir=/Users/${user.name}/${environment.type}/${spm.alias}o
 
product.repo=
fix.repo=
 
is.license.key.alias=
um.license.key.alias=
 
#dev/default configurations settings
 
# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
#is.memory.init=128
#is.memory.max=256
#um.memory.init=512
#um.memory.max=512
#um.memory.direct=1G
 
 
#bootstrap server
#environment.type=server
#spm.host=
#spm.port=
#user.name=
#os.username=${user.name}
#os.password=
# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
#is.memory.init=128
#is.memory.max=256
#um.memory.init=512
#um.memory.max=512
#um.memory.direct=1G
 
 
#bootstrap server
environment.type=cluster
spm.hosts=[]
um.host=
is.hosts=[]
user.name=
os.username=${user.name}
os.password=
# customized memory configurations for your environment
# be careful and put the values exactly as they come from the YAML export
is.memory.init=128
is.memory.max=256
um.memory.init=512
um.memory.max=512
um.memory.direct=1G
 
#skip fix validation util it gets resolved
skip.fix.dep.validation=true
````

For all properties that are not under the cluster section, use the values you've used in the previous stages.

Re-import the template and apply. Expected time of installation and configuration varies on your network but will be on average over 15m.
````
[user@linuxbox tutorial]$ ant up
...
BUILD SUCCESSFUL
Total time: ....
````

If you had not achieving the goals of this tutorial stage, just use the following command to checkout everything that needed to be done so far. Make a note about your modifications of `environment/default/env.properties` because the version that you'll check out will overwrite them.
````
[user@linuxbox tutorial]$ git checkout stage-09b
Switched to branch 'stage-09b'
````

# Summary
Congratulations !!!   
You've completed your first template development and now know how to develop, test and use composite templates for provisioning for simple local or complex, multi-host, multi-layer environments with products, fixes, runtime instances and configuration.
