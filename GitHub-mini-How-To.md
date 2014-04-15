# Recommended applications
 - [SourceTree](http://www.sourcetreeapp.com) for Windows/Mac
 - GitHub for [Windows](https://windows.github.com)/[Mac](https://windows.github.com)
 - `git` from terminal
 - [others](http://git-scm.com/downloads/guis)

# Existing tutorials and help
 - [Google](https://www.google.com/search?q=git+tutorial+espa%C3%B1ol), [tutorial 1](http://elweb.co/git-tutorial-1-en-espanol/), [tutorial 2](http://charliedontcode.com/programacion/2011/11/27/tutorial-de-git-en-espanol.html), [book](http://git-scm.com/book/es), ...
 - https://help.github.com

# Working with Git locally and syncing GitHub
   - [Remote repository](https://help.github.com/articles/about-remote-repositories)
   - [Fetching remote](https://help.github.com/articles/fetching-a-remote)
   - [Syncing a fork](https://help.github.com/articles/syncing-a-fork) — `fetch`, `merge`
   - [3.2 Git Branching - Basic Branching and Merging](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging), [StackOverflow](http://stackoverflow.com/questions/1453129/git-create-branch-from-current-checked-out-master), [other](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)

# Writing, linking information
 - [references](https://help.github.com/articles/writing-on-github#references)
 - [mentions](https://help.github.com/articles/mentions-on-github-pages)

# How to commit
Structure:

    Short name.
    
    Description.
    Related issues.
    Collaborators.

Example:

    Preparation for new listener registration system.
    
    Pre-factoring of package edu.illinois.codingspectator.listeners.
    It relates to issue karlitrotski/CodingSpectator/#5.
    Pair programming with @JurajKubelka.

Real example [commit](/karlitrotski/CodingSpectator/commit/9d97fb272a262be12588b7590cef9a265ddfca80), [issue](/karlitrotski/CodingSpectator/issues/5). When someone has a question about it, s/he knows where to ask.

# Working strategy 

 - It is recommended do small commits. Small commits are easy to understand. 
 - For each team (or issue) I recommend you to create new branch. Please call it as your name on GitHub. For example `jurajkubelka`, o `canai`. For example we did branch called [`cinai-issue5-example`](/karlitrotski/CodingSpectator/compare/cinai-issue5-example). We know it is just an example, we will likely not use it, but we have a link to interested source code.
 - `master` branch is always works. It is our `baseline`.

# Lifecycle

 - Pull (update) code from server
 - Create my new branch
 - Commit
 - Push to server
 - Update my branch according to `master` branch
 - Publish my code to `master` branch