# Project Structure and Navigation Through the Tutorial Steps

1. Create new project working folder, for example CommandCentralProjects. Go into the folder and checkout  the git repository https://github.com/SoftwareAG/sagdevops-template-dev-guide

```bash
mkdir CommandCentralProjects
git clone --recursive https://github.com/SoftwareAG/sagdevops-template-dev-guide.git
cd sagdevops-template-dev-guide
```

This command will checkout the a layout of a composite template project. It looks like this

```
build.xml
antcc/
environments/
  default/
    env.properties
templates/
   tutorial/
     template.yaml
```

The project uses the **antcc** library (https://github.com/SoftwareAG/sagdevops-antcc) and follows it default layout. This significantly simplifies the development of the composite templates by reducing the number of steps needed to upload, run and check the execution status of a composite template.

The tutorial template can be found in `templates/tutorial/template.yaml` file.

The `environment/default/env.properties` file is a set of default input parameters inputs for the composite template execution.

2. Verify installed tools by running ant command to get short usage help from antcc library:

```bash
[user@linuxbox tutorial]$ ant -p
Buildfile: /home/user/...

Main targets:
 agent      Bootstrap local SPM agent
 all        End to end automation
 apply      Apply template and wait
 backup     Backup local Command Central
 boot       Bootstrap local Command Central
 build      Build project assets
 clean      Clean project from build artifacts
 client     Bootstrap local CC CLI tool
 help       Usage help
 ...
```

3. We'll use git branches to navigate through the steps of the tutorial. After the initial checkout please execute the following command

```bash
[user@linuxbox tutorial]$ git branch -r
  origin/HEAD -> origin/stage-00
  origin/stage-00
  origin/stage-01
  origin/stage-02a
  origin/stage-02b
  origin/stage-03
  origin/stage-04
  origin/stage-05
  origin/stage-06
  origin/stage-07
  origin/stage-08a
  origin/stage-08b
  origin/stage-09a
  origin/stage-09b
```

By checking out the repository you're already on `stage-00` and your project layout is set up. You can now begin your composite template development.
