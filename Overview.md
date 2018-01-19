> This guide is designed for Command Central v10

Command Central composite templates allow organizations start practicing DevOps methodology where IT system management is handled in a very similar manner as the software development lifecycle and becomes part of it.

A composite template is essentially an application that requires design, development, testing, packaging, deployment, and use. It should be handled as any other source code: placed under version control system, go through development and delivery pipelines which can be automated.

The composite template uses declarative language as its core but also allows to incorporate imperative aspects. The core template definition describes what the target environment should be, and not how to get to that state. _The how_ is calculated by the Command Central based on the current state and the target state. However, the environment state can be further tuned by execution of specific custom actions at different phases of the template application. The combination of the two provides a powerful framework to automate a wide range of provisioning use cases.

Command Central is going to provide a Web UI tooling for composite template development at some point, but until such tooling is available, templates can be developed using a YAML-enabled text editor and Command Central command line tools.

## Getting Ready

You need Windows, Mac or Linux workstation with **the Internet access** and credentials for SAG Software Download Center, plus 20 GB of free disk space.

1. Install Java and Apache Ant

To be able to use the [antcc framework](https://github.com/SoftwareAG/sagdevops-antcc) the following prerequisites must be installed:

* Java 1.8.x
* Apache Ant 1.9.x

2. Install Git client

To follow this tutorial you will need a Git client and a very basic git knowledge. The tutorial is created in steps which can be directly referenced using code branches of [this GitHub project](https://github.com/SoftwareAG/sagdevops-template-dev-guide).

3. Install and configure Command Central development server

You will need:

* Empower Software Download Center credentials (email and password)
* Licensed Integration Server and Universal Messaging products available for download from Empower SDC

Setup Command Central server on your **local workstation** and configure it with required credentials, repositories, licenses to run the tutorial.

> The easiest way to setup Command Central setup is to use [Command Central Server project](https://github.com/SoftwareAG/sagdevops-cc-server)

> IMPORTANT: On Windows run commands below 'As Administrator'

```bash
mkdir CommandCentralProjects
git clone --recursive https://github.com/SoftwareAG/sagdevops-cc-server.git
cd sagdevops-cc-server

ant boot -Daccept.license=true
ant up -Denv=tutorial
```

> NOTE: the setup process may take up to an hour or more

For more details see [Command Central Server project](https://github.com/SoftwareAG/sagdevops-cc-server/blob/release/101oct2017/README.md)