### Download Eclipse Indigo

1. Download the Indigo version of Eclipse for RCP and RAP Developers from http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/indigor.

### Check out plug-in to patch

1. Switch to the indigo branch for CodingSpectator.
1. Ensure that any plug-ins you check out will be in the plug-ins/indigo directory.
1. Go to the "Plug-ins" view of Eclipse and select the plug-in you'd like to patch. Then, right click on the plug-in and checkout the source code of the plug-in from the CVS repository.
1. In the "Import Plug-ins and Fragments" dialog, select "Import the indicated version" (this is the default).
1. Clean the workspace and ensure that "Build Automatically" is not selected. This prevents Eclipse from generating any javadocs, html files, etc that could be mistakenly added to the initial commit.
1. Commit the checked out version of the plug-in into the git repository of CodingSpectator at "plug-ins/indigo". It's all right to include the CVS metadata files. Please include the version of the plug-in that you're committing in the commit message.
```
Initial commit of xxx.xxx.xxx

v2011xxxxxx-xxxx

This commit belongs to issue #206.
```

### Patching the plug-ins

1. 