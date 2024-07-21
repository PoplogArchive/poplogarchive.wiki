# The Itch

The GOSPL collection outlined the structure of a "package/project" as a folder that has the following structure:

```
mypackage
├── auto/     ;;; Added to -popautolist- when package is loaded.
├── docs/     ;;; Documentation added to -veddoclist- when package is loaded.
├── help/     ;;; User how-to files added to -vedhelplist- when package is loaded.
├── include/  ;;; Include files, added to -popincludelist- when the project is loaded.
├── init.p    ;;; Initialization file, loaded immediately the project is loaded.
├── lib/      ;;; Optional libraries added to -popuseslist- when the project is loaded.
├── ref/      ;;; Reference documentation added to -vedreflist- when the project is loaded.
├── src/      ;;; Source code files added to -vedsrclist- when the project is loaded.
└── teach/    ;;; Tutorial files added to -vedteachlist- when the project is loaded.
```

This left several gaps:

- You can only load projects that are on your local system, so there's no equivalent to a "URL".
- Once they are loaded on your system, where should you put them?
- Adding a project does not load any libraries, only extends the search paths, requiring a second step to get anything done.
- Libraries are loaded via the search-paths and hence form a single flat name space, which fails "if one why not many" test.
- There is no meaningful way to version projects.

# The Plan

Packages are folders (sub-paths) within git repositories in the above format. A new Pop-11 keyword `using` is the gateway to utilising these remote packages. The main form looks like this:

```
;;; Format
using LIB, ... from PACKAGE = URL;

;;; Example
using named_args from gospl_pop11 = 'https://github.com/sfkleach/GOSPL/gospl/project-collection/pop11';
```

This performs the following jobs:

- It verifies that this on a list of approved repos or requires the user to approve it.
- Checks the user's cache (in $poplib) for a matching git repo.
- If it is not present in the cache it clones the repo (with depth 1) into the cache.
- Then it registers the local name (e.g. `gospl_pop11`) for subsequent use.
- Then it performs the initial load of the package (i.e. extends paths and loads init.p)
- For each of the named libraries, it checks they are available in the lib folder and loads them.
  - During these loads, these libraries are guaranteed to be at the front of the search lists.



# The Vision


