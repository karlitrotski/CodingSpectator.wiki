# Introduction

Up-to-date information is on the [original page](https://github.com/vazexqi/CodingSpectator/wiki/Contributing-to-CodingSpectator). You can follow these instructions accordingly for this repository. Keep in mind you want to use this repository :-)

# How to compile

You can follow this [instructions](https://github.com/vazexqi/CodingSpectator/wiki/Contributing-to-CodingSpectator)

# Important checks

 - be sure you use the right Eclipse version
 - ensure that you use Java 1.6
   - in Eclipse Preferences / Java / Installed JREs, there is Java 1.6 selected, and
   - in Execution Environments below all environments (except JavaSE-1.7) has a compatible JRE selected
   - in Eclipse Preferences / Java / Compiler, the compiler compliance level is set to 1.6

# Suggestions for the building process

 1. Disable `Build Automatically` in `Project` menu,
 2. clean all the projects from menu `Project`, `Clean...`; set `Clean all projects`, disable `Start a build immediately`, and press `OK`,
 3. you can keep `edu.illinois.bundleupdater.*` projects closed, otherwise they will produce an exception at Eclipse startup,
 4. build last four projects at the bottom (`org.tmatesoft...`, `org.supercsv`, `org.jcommander`, `org.hsqldb`) by selecting them in the Project Explorer and choosing `Build Project`,
 5. build `org.eclipse.*` projects,
 6. build `edu.*` projects,
 7. once you can execute Eclipse (see next section), you can enable `Build Automatically` in `Project` menu; remember to disable it whenever you have building issues.

# How to run code after successful build

 1. Go to menu `Run`, `Run Configurations...`, and choose `Usage Data Monitoring (Local)`,
 2. Option `Run a product:` should be set to `org.eclipse.platform.ide`,
 3. `Runtime JRE` should be set into `Java 1.6.0 ...`,
 2. if you use Apple OS X, you need to add `-XstartOnFirstThread` into `Arguments`,
 3. validate plugins in `Plug-ins` tab; all `Workspace! plug-ins should be selected, all `Target Platform` should be selected (you can get rid of `org.eclipse.pp.usagedata.*` packages,
 4. press `Apply` to accept changes and press `Run` to execute the Eclipse,
 5. Eclipse with a blue `I` icon at the bottom should appear; check used plug-ins in `About Eclipse Platform`, `Installation Details`, `Plug-ins` dialog where you should find a lot of `edu.illinois.*` plug-ins.

# Possible errors

[Juraj](https://github.com/JurajKubelka): If I ignore an _API baseline_ error, I have only the expected error about _execution environment_ (see below). And yes, I have about 2000 warnings :-)

## Expected error

See the [original page](https://github.com/vazexqi/CodingSpectator/wiki/Contributing-to-CodingSpectator#expected-problems). There is nothing to do.

    Build path specifies execution environment J2SE-1.4. There are no JREs installed in the workspace that are strictly compatible with this environment.

## Problem with `git submodule update`

    jura$ git submodule init
    Submodule 'submodules/bundle-updater' (git@github.com:reprogrammer/BundleUpdater.git) registered for path 'submodules/bundle-updater'
    jura$ git submodule update
    Cloning into 'submodules/bundle-updater'...
    Permission denied (publickey).
    fatal: Could not read from remote repository.
    
    Please make sure you have the correct access rights
    and the repository exists.
    Clone of 'git@github.com:reprogrammer/BundleUpdater.git' into submodule path 'submodules/bundle-updater' failed

Solution: GitHub does not know your SSH key, see your [settings page](https://github.com/settings/ssh). There should be at least one SSH key. But it does not mean it is the one used by command `git`. You can find more help on the [same page](https://github.com/settings/ssh).


## Problems with `JCommander`

    JCommander cannot be resolved to a type
    Package 'com.beust.jcommander' does not exist in this plug-in
    The import com.beust cannot be resolved

Solution:
 1. Disable `Build Automatically` in `Project` menu,
 2. clean all the projects from menu `Project`, `Clean...`; set `Clean all projects`, disable `Start a build immediately`, and press `OK`,
 3. find project `org.jcommander`, choose in menu `File`, `Refresh`,
 4. choose in menu `Project`, `Build Project`. It should be without errors,
 5. now you can build all projects from `Project`, `Build All`.

## Syntax errors

    Syntax error, 'for each' statements are only available if source level is 1.5 or greater	

Solution:
 1. If you use Java SE 8, install and use Java SE 6

## API Baseline

    An API baseline has not been set for the current workspace.

Solution:
 1. Open `preferences` in `Window` menu, find `Plug-in Development`, `API Baselines`,
 2. Choose `warning` for `Missing API baseline`.

**We should set-up one**, but I do not know nothing about it. We should learn about it. If someone knows, please explain us.

## Package does not exist in this plug-in

    Package 'org.hsqldb.auth' does not exist in this plug-in	MANIFEST.MF

Some plug-ins needs to download files from the Internet. If it fails, it is necessary to try it again. I have had problems to just clean and build a related project. You can find `build.xml` file in appropriate project. For example for the package 'org.hsqldb.auth' it is 'org.hsqldb' project. Here find and select `build.xml` file, from context menu select `Run As..` / `Ant Build...`. In the window you can select first `remove-files` and press `apply` and `run`. Then you go again to  `Run As..` / `Ant Build...` and select `install-jars [default]`, press `Apply`, `Run`.

The missing files should appears in project directory. If they do not appear, it good to try `Refresh` project.

## Must override a superclass method error

If you have that kind of errors, see [page](http://javarevisited.blogspot.com/2013/02/must-override-superclass-method-java-eclipse.html)

Or it is better to set in `Help` / `Preferences` / `Java/Compiler`, property `Compiler compliance level` to `1.6`. 

## Problem: failed to create task or type eclipse.refreshLocal

See [page](http://www.srccodes.com/p/article/34/problem-failed-to-create-task-or-type-eclipse-refreshlocal).

## org.eclipse.swt.SWTException: Invalid thread access while launching eclipse on macosx

You need to have the -XstartOnFirstThread switch when starting the application, see [page](http://stackoverflow.com/questions/7904388/swt-invalid-thread-access-on-mac-osx-eclipse-helios).

## Unknown resolutions

For now those errors do not affect build process. I can successfully build it, run it, and test it. If anybody know how to solve them, please edit this page and inform us. Usually they disappear after yet another `Clean all`, `Build All` iteration.

    The attribute description is undefined for the annotation type Parameter
    The attribute names is undefined for the annotation type Parameter