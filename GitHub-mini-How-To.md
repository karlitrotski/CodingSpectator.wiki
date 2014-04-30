# Recommended applications
 - [SourceTree](http://www.sourcetreeapp.com) for Windows/Mac
 - GitHub for [Windows](https://windows.github.com)/[Mac](https://windows.github.com)
 - [`git` in terminal](http://git-scm.com)
 - [TortoiseGit](https://code.google.com/p/tortoisegit/) for Windows
 - [others](http://git-scm.com/downloads/guis)

# Git — Existing books, help, and tutorials
 - [**Book Pro Git en español**](http://git-scm.com/book/es), [Book Pro Git in english](http://git-scm.com/book/en)
   - **recommended chapters:** 
     - [1.3 Getting Started - Git Basics](http://git-scm.com/book/en/Getting-Started-Git-Basics)
     - [1.5 Getting Started - First-Time Git Setup](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup)
     - [2.5 Git Basics - Working with Remotes](http://git-scm.com/book/en/Git-Basics-Working-with-Remotes)
     - [2.6 Git Basics - Tagging](http://git-scm.com/book/en/Git-Basics-Tagging)
     - [Chapter 3 - Git Branching](http://git-scm.com/book/en/Git-Branching)
 - https://help.github.com
 - [git - the simple guide](http://rogerdudler.github.io/git-guide/) — Thanks Carlo for the link :-)
 - [Google](https://www.google.com/search?q=git+tutorial+espa%C3%B1ol), [tutorial 1](http://elweb.co/git-tutorial-1-en-espanol/), [tutorial 2](http://charliedontcode.com/programacion/2011/11/27/tutorial-de-git-en-espanol.html) ...
   - [About remote repositories](https://help.github.com/articles/about-remote-repositories)
   - [Fetching remote](https://help.github.com/articles/fetching-a-remote)
   - [Syncing a fork](https://help.github.com/articles/syncing-a-fork) — `fetch`, `merge`
   - [3.2 Git Branching - Basic Branching and Merging](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging), [StackOverflow](http://stackoverflow.com/questions/1453129/git-create-branch-from-current-checked-out-master), [other](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)

# GitHub — Writing and linking information
 - GitHub uses several edit modes. **Markdown** is a default one. See [Markdown documentation](https://help.github.com/categories/88/articles)
 - [**references**](https://help.github.com/articles/writing-on-github#references) — make references to issues like this karlitrotski/CodingSpectator#5
 - [**mentions**](https://help.github.com/articles/mentions-on-github-pages) — you can mention persons like this @JurajKubelka, @katlitrotski.

You can use references and mentions on _issues_ (in comments, description, etc.) and in _commits_. I think it does not work on wiki pages.

# How to commit
Structure:

    Short name.
    
    Description.
    Related issues.
    Collaborators (if any, you do not have to write yourself, because your name appears with every commit).

_Short name_ and _description_ help to understand the objective of commit. _Related issues_ help to interconnect commits with issues on the web. So it is easier to navigate on the GitHub web. _Collaborators_ keeps track of people who are in charge of the commit. So, other people can ask not only the person who made the commit, but also to other collaborators. And for the purpose of evaluation for the course it is also useful :-)

Example:

    Preparation for new listener registration system.
    
    Pre-factoring of package edu.illinois.codingspectator.listeners.
    It relates to issue karlitrotski/CodingSpectator/#5.
    Pair programming with @cinai.

Real examples: [commit](/karlitrotski/CodingSpectator/commit/9d97fb272a262be12588b7590cef9a265ddfca80), [commit with better example](/karlitrotski/CodingSpectator/commit/70bd678023fe0f6c640bf6085f191d6084e892dc), [issue](/karlitrotski/CodingSpectator/issues/5). When someone has a question about it, s/he knows where to ask.

# Recommended workflow

 - It is recommended do small commits. Small commits are easy to understand. 
 - For each team (and/or issue) it is recommend to create new branch. Call it as your name on GitHub. For example `jurajkubelka`, o `canai`. For example we did branch called [`cinai-issue5-example`](/karlitrotski/CodingSpectator/compare/cinai-issue5-example). We know it is just an example, we will likely not use it, but we have a link to interested source code.
 - When you finish your work, you will merge your branch to `master` and then you can delete your branch. Remember that branches are just pointers to commits. So, you will delete that pointer, not your code. And it is useful to delete the branch when you are ready, otherwise there will be a mess of unused branches.
 - Whenever you want/need you can get (merge) any changes to your branch. 
 - **Important:** `master` branch always works. It is our `baseline`. Commit to `master` only working code.