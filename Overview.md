# Overview

This guide is designed for Command Central v10. If you have Command Central v9 upgrade it to v10 as many features described in this guide will not be available.

Command Central composite templates allow organizations using Command Central to start practicing DevOps methodology where IT system management is handled in a very similar manner to the software development lifecycle and becomes part of it.

Composite template is essentially an application that requires design, development, testing, packaging, deployment and use. It should be handled as any other source code: placed under version control system, go through development and delivery pipelines which can be automated.

Composite template uses declarative language as its core but also allows to incorporate imperative aspects. The core template definition describes what the target environment should be, and not how to get to that state. The how is calculated by the Command Central based on the current state and the target state. However, the environment state can be further tuned by execution of specific custom actions at different phases of the template application. The combination of the two provides powerful framework to automate wide range of provisioning use cases.

Command Central is going to provide a web-based UI tooling for composite template development, but until such tooling is available, templates can be developed using a text editor and CC CLI (command line tool).
Composite Template Development Tutorial

# Getting Ready

## Requirements
You need Windows, Mac or Linux workstation with Internet access and credentials for SAG Software Download Center, plus 20 GB of free disk space.


## Docker

>Using Docker greatly simplifies your development workflow and reduces

Install Docker for your operating system.

## GitHub access and Git client
To follow this tutorial you will need a git client and very basic git knowledge. The tutorial is created in steps which can be directly referenced using branches in the public SoftwareAG project that can be found under https://github.com/SoftwareAG/sagdevops-template-dev-guide