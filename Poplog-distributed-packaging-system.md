# The Itch

The GOSPL collection outlined the structure of a "package/project" as a folder that has the following structure:

```
mypackage     ;;; Name of package.
├── auto/     ;;; Added to -popautolist- when package is registered.
├── docs/     ;;; Documentation added to -veddoclist- when package is registered.
├── help/     ;;; User how-to files added to -vedhelplist- when package is registered.
├── include/  ;;; Include files, added to -popincludelist- when the project is registered.
├── init.p    ;;; Initialization file, part of the base load of the project.
├── lib/      ;;; Optional libraries added to -popuseslist- when the project is registered.
├── ref/      ;;; Reference documentation added to -vedreflist- when the project is registered.
├── src/      ;;; Source code files added to -vedsrclist- when the project is registered.
└── teach/    ;;; Tutorial files added to -vedteachlist- when the project is registered.
```

This left several gaps:

- You can only load projects that are on your local system, so there's no equivalent to a "URL".
- Once they are loaded on your system, where should you put them?
- Adding a project does not load any libraries, only extends the search paths, requiring a second step to get anything done.
- Libraries are loaded via the search-paths and hence form a single flat name space, which fails "if one why not many" test.
- There is no meaningful way to version projects.
- Normally you want libraries to load quietly and only once but only -uses- does this and relies on the library name being bound to a top-level variable identifier, which makes no sense.
- Aaron Sloman's package format is similar but stutters the package name (`mypackage/mypackage.p`) rather than use a fixed name (`mypackage/init.p`).

# The Plan

Packages are folders (sub-paths) within git repositories in the above format. A new Pop-11 keyword `using` is the gateway to utilising these remote packages. The main form looks like this:

```
;;; Format
using LIB, ... from PACKAGE = URL;

;;; Examples
using named_args from gospl_pop11 = 'https://github.com/sfkleach/GOSPL/gospl/project-collection/pop11';
```

This performs the following jobs:

- It verifies that this on a list of approved repos or requires the user to approve it.
- Checks the user's cache (in $poplib) for a matching git repo.
- If it is not present in the cache it clones the repo (with depth 1) into the cache.
- Then it registers the package name (e.g. `gospl_pop11`) for subsequent use.
- The paths are extended.
- Then it performs the initial load of the package (i.e. extends paths and loads init.p)
- For each of the named libraries, it checks they are available in the lib folder and loads them.
  - During these loads, these libraries are guaranteed to be at the front of the search lists.

Abbreviated versions are available for common scenarios. The most important of which are:

```
# Simply registers the package with a local name. Base load is not performed.
using PACKAGE = URL;
# Same as: using from PACKAGE = URL; 

# Registers the package and performs the base load i.e. without any additional libraries.
# This is useful when the users $poplib/init.p registers the packages without any loading.
using PACKAGE;
# Same as: using PACKAGE from PACKAGE;

# Or a combination of the above.
using PACKAGE from URL; 
# Same as: using PACKAGE from PACKAGE = URL;
```

N.B. Another alternative should be that the URL a file path.

# The Vision

TO BE DONE




