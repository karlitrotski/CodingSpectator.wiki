# Introduction

Up-to-date information is on the [original page](https://github.com/vazexqi/CodingSpectator/wiki/Contributing-to-CodingSpectator). You can follow these instructions accordingly for this repository. Keep in mind you want to use this repository :-)

# Possible errors

[Juraj](https://github.com/JurajKubelka): If I ignore an _API baseline_ error, I have only the expected error about _execution environment_ (see below). And yes, I have about 2000 warnings :-)

## Expected error

See the [original page](https://github.com/vazexqi/CodingSpectator/wiki/Contributing-to-CodingSpectator#expected-problems). There is nothing to do.

    Build path specifies execution environment J2SE-1.4. There are no JREs installed in the workspace that are strictly compatible with this environment.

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

## Unknown resolutions

For now those errors do not affect build process. I can successfully build it, run it, and test it. If anybody know how to solve them, please edit this page and inform us. Usually they disappear after yet another `Clean all`, `Build All` iteration.

    The attribute description is undefined for the annotation type Parameter
    The attribute names is undefined for the annotation type Parameter