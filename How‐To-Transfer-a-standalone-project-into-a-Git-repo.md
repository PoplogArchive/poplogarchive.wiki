The Poplog Archive contains ~20 standalone projects which would most naturally be hosted in a public repository such as GitHub. As part of taking on the Poplog Archive, we are actively transferring as many projects as makes sense into GitHub as part of the GetPoplog organisation (in order to share ownership). Because these projects are typically independent we are choosing to host them as individual repos rather than folders in a single mono-repo.

This wiki page documents the process of transferring one of the standalone projects, namely `abbott` by [Steve Allen](https://www.curiousdog.org/Steve/index.htm), into a [git repo](https://github.com/GetPoplog/abbott).

# Step 0: Objectives

- To transfer a top-level folder in the Poplog Archive into GitHub.
- But to ensure the website is not affected in any visible way (at least at this stage of organizing the archive).

# Step 1: Decide which project to transfer

- I have a spreadsheet in which I record my rough-and-ready classification of the top-level folders of the whole archive. 
- The tags "Project", "Package" or "lib" are all relevant.
- I picked `abbott` because it presented itself as clearly completely self-contained.

# Step 2: Research the Assets

This was the first time I looked properly into the contents of the `abbott` folder. Interestingly, the source code had been packed into a tarball for easy download - which is superfluous on a GitHub repo. The other files were about the presentation as a web-site. Many/most of the hyperlinks had bit-rotted, although I was able to track down [the web page of the original author, Steve Allen](https://www.curiousdog.org/Steve/index.htm).

It seemed to me that to host this as a GitHub project, we would want to unpack the tarball and maintain the src files, then recreate the tarball on update.

# Step 3: Implementation

- Create the source repository in GitHub and clone the nearly empty repo to a suitable local machine.
- Download a copy of the `abbott` folder and install the files into the repo and start building the initial commit.
- Unpack the source files into a suitable local folder and remove the tarball.
  - Because I plan to introduce a distributed packaging system the new folder should fit into that scheme (i.e. `src`).
- Automate the recreation of the tarball after the update.
  - GetPoplog has a preference for using `Makefile`s for automation, also sooner or later we will roll over to `just`.
  - Other choices would have been `bash` and `python3`. See [link](https://github.com/GetPoplog/Seed/wiki/Implementation-Guidelines).
- Once that is working, push the initial commit to the github repo.
  - - In reality I performed many local commits and then squashed them at the end creating a single "Initial Commit"
- Extend the [.justfile](https://github.com/GetPoplog/poplogarchive/blob/main/.justfile) that updates the Poplog Archive from the repository.
  - Record this update in the [poplogarchive repo](https://github.com/GetPoplog/poplogarchive).
- On PoplogArchive, move the current abbott folder aside and `git clone` the repo into place.
- Then run the update script to recreate the tarball.
- Verify it all works.

# Summary

This left me with:

1. An `abbott` repo that will be maintained in GitHub, with unpacked source code.
2. A 1-line script that pulls any updates into the Poplog Archive and rebuilds the tarball.
3. The result appears to be no different to an outside observer.







