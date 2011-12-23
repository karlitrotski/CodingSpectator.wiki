### Download Eclipse Indigo SR1

1. Download the Indigo SR1 version of Eclipse for RCP and RAP Developers from http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/indigosr1/.

### Check out the plug-in to patch

1. Switch to the indigo-sr1 branch for your local CodingSpectator git repository.
1. Ensure that any plug-ins you check out will be in the "plug-ins/indigo-sr1" directory.
1. Go to the "Plug-ins" view of Eclipse and select the plug-in you'd like to patch. Then, right click on the plug-in and select "Import As > Project from a Repository...".
1. In the "Import Plug-ins and Fragments" dialog, select "Import the indicated version" (this is the default).
1. Clean the workspace and ensure that "Build Automatically" is not selected. This prevents Eclipse from generating any javadocs, html files, etc that could be mistakenly added to the initial commit.
1. First you would need to _disconnect_ the packages from the CVS directories. This prevents Eclipse from generating extra CVS metadata after we apply the patches. Right-click on the plug-in in Eclipse, select Team > Disconnect... 
1. In the dialog that pops-up, delete the the CVS metadata.
1. Commit the checked out version of the plug-in into the git repository of CodingSpectator at "plug-ins/indigo-sr1". Please make sure that you do not include the CVS metadata files. Please include the version of the plug-in that you're committing in the commit message.
```
Initial commit of xxx.xxx.xxx 

v2011xxxxxx-xxxx

This commit belongs to issue #338.
```

### Check out the UDC plug-ins to patch

The source code of UDC plug-ins reside in a different CVS repository. Thus, you cannot check the source of UDC plug-ins from the "Plug-ins" view. To check out the source code of UDC plug-ins used in Indigo take the following steps.

1. Add the CVS repository `:pserver:anonymous@dev.eclipse.org:/cvsroot/technology` to the "CVS Repositories" view of Eclipse.
1. Browse to the `HEAD/org.eclipse.epp` folder inside the CVS repository.
1. Right-click on the `org.eclipse.epp` folder and select "Configure Branches and Versions...".
1. Open the `MANIFEST.MF` file of one of the `org.eclipse.epp.usagedata.*` plug-ins. Some checked tags should appear in the area entitled "New tags found in the selected files:".
1. Click on the "Add Checked Tags" button.
1. Click on the "OK" button.
1. Browse to `Versions/org.eclipse.epp/org.eclipse.epp INDIGO_R` inside the CVS repository.
1. Find and check out the `org.eclipse.epp.usagedata.feautre` bundle tagged as `INDIGO_R`.
1. Make the initial commit of `org.eclipse.epp.usagedata.feautre` into "plug-ins/indigo-sr1" folder.
1. Replace `"license-feature-version="3.7.0.qualifier"` by `license-feature-version="3.7.1.qualifier"` in `plug-ins/indigo-sr1/org.eclipse.epp.usagedata.feature/feature.xml` and commit the change.

### Patch the plug-ins

1. Navigate to the root directory of CodingSpectator.
1. Select the plug-in that you wish to generate a patch for.
1. `git log directory-of-plugin` where directory-of-plugin is like "plug-ins/indigo/org.eclipse.ltk.core.refactoring".
1. Scroll to the bottom of the log and note the SHA for the initial commit. Call this InitialSHA.
1. `git diff InitialSHA master directory-of-plugin > someFile.patch`
1. Navigate back to your instance of Eclipse Indigo SR1.
1. Right-click on the plug-in to patch and select "Team > Apply Patch...".
1. Choose someFile.patch that was generated in the previous steps.
1. In the next dialog, select "Apply the patch to the workspace root".
1. The patch contents will begin with "a/plug-ins/indigo". So, set the "Ignore leading path name segments:" to 3.
1. In the "Apply Patch" dialog, exclude all changes to **bin**. Select the changes to **bin**, right-click on them and select "Exclude". 
1. In the "Apply Patch" dialog, mark the "Generate a .rej file for unmerged hunks". Reject files will help you manually patch the files that Eclipse has failed to fully patch.
1. Review the changes and check that the patch can apply cleanly. Any changes that cannot be applied cleanly should be performed by hand.
1. Commit the patched version
```
Patched xxx.xxx.xxx 

This commit belongs to issue #338.
```
