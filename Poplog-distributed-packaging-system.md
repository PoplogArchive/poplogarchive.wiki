WORK IN PROGRESS!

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
- Normally you want libraries to load quietly and only once but only -uses- does this and relies on the library name being bound to a top-level variable identifier, which clutters up the global name space.
- Aaron Sloman's package format is similar but stutters the package name (`mypackage/mypackage.p`) rather than use a fixed name (`mypackage/init.p`).

# The Vision

Today I plan on starting a new project called Shazam! To get the ball rolling, I create an initial project folder structure using the `poplog init` command.

```sh
% poplog init shazam
% tree shazam
shazam/
├── README.md
├── auto
│   └── README.md
├── help
│   └── shazam
├── init.p
└── lib
    └── README.md

3 directories, 5 files
```

I want to make use of the ctbrackets library, which is available from the pop11 package of the gospl registry. So I change working directory and edit the `init.p` file.

```
% cd shazam
% poplog ved init.p
```

We open `init.p` and see this:

```
;;; Project: shazam
;;; Created: Sat 10 Aug 17:17:25 UTC 2024
;;; Author: Stephen Leach
```

We add a single `using` statement:

```
;;; Project: shazam
;;; Created: Sat 10 Aug 17:17:25 UTC 2024
;;; Author: Stephen Leach

;;; Trace the activity of the using syntax.
syspr -> pop_using_trace; 

using ctbrackets from gospl.pop11;
```

We load that file and a couple of informational messages are printed out:

```
;;; DOWNLOADING FOLDER gospl/project_collection/pop11 FROM https://github.com/sfkleach/GOSPL
;;; DOWNLOADED PACKAGE pop11 INTO $poplib/.cache/https%3A%2F%2Fgithub.com%2Fsfkleach%2FGOSPL/gospl%2Fproject_collection%2Fpop11
;;; LOADING FILE init.p FROM PACKAGE gospl.pop11 VERSION 1.2.0
;;; LOADING LIB ctbrackets
```

Nice! The GOSPL collection is already known to the system, so it was able to discover the `gospl.pop11` package, acquire the sources, load the base package and then load the ctbrackets library.

I also want to use the `dict` library from the GetPoplog package. By contrast with GOSPL, the GetPoplog package is part of the GetPoplog distribution, which I used to install Poplog. I extend my `shazam/init.p` to look like this:

```
;;; Project: shazam
;;; Created: Sat 10 Aug 17:17:25 UTC 2024
;;; Author: Stephen Leach

;;; Trace the activity of the using syntax.
syspr -> pop_using_trace;

using ctbrackets from gospl.pop11;
using dict from getpoplog;
```

Now when I reload the file I see these messages:

```
;;; LOAD FILE init.p FROM PACKAGE getpoplog VERSION 2.7.1
;;; LOAD LIB dict
```

As I progress my project, I think it is a good idea to pin down the versions of the packages that I am using. So I revise my `shazam/init.p` as follows. Note that I use the Pop-11 matcher syntax (slightly extended to support comparison operators).

```
;;; Project: shazam
;;; Created: Sat 10 Aug 17:17:25 UTC 2024
;;; Author: Stephen Leach

;;; Trace the activity of the using syntax.
syspr -> pop_using_trace;

using ctbrackets from gospl.pop11 version 1.2 ..< 1.3;  ;;; Any 1.2.* version.
using dict from getpoplog version 2.3 ... latest;       ;;; Any 2.* version from 2.3 onwards.
```

By adding in the versions, this does mean that there can be a conflict when I load other projects that have versions specified. Because the first one that is loaded wins, I can fix this either by specifying a version that is compatible or by overriding the version (which will generate a warning).

```
;;; Project: shazam
;;; Created: Sat 10 Aug 17:17:25 UTC 2024
;;; Author: Stephen Leach

;;; Trace the activity of the using syntax.
syspr -> pop_using_trace;

using ctbrackets from gospl.pop11 version 1.2 ..< 1.3;  ;;; Any 1.2.* version.

dlet pop_using_force_version = true                     ;;; Force the latest version using dynamic local syntax.
in
    using dict from getpoplog version latest;           
enddlet
```



# The Plan

## Main form

Packages are folders (sub-paths) within git repositories in the above format. A new Pop-11 keyword `using` is the gateway to utilising these remote packages. The main form looks like this:

```
;;; Format
using LIB, ... from [PACKAGE...] = URL;

;;; Examples
using named_args from [pop11 gospl] = 'https://github.com/sfkleach/GOSPL/gospl/project-collection/pop11';
```

This performs the following jobs:

- Registration
  - It verifies that this on a list of approved repos or requires the user to approve it.
  - Checks the user's cache (in $poplib) for a matching git repo.
  - If it is not present in the cache it clones the repo (with depth 1) into the cache.
  - Then it registers the package name (e.g. `gospl_pop11`) for subsequent use.
- Base Load
  - The paths are extended.
  - Then it performs the initial load of the package (i.e. extends paths and loads init.p)
- Load
  - For each of the named libraries, it checks they are available in the lib folder and loads them.
  - During these loads, these libraries are guaranteed to be at the front of the search lists.
  - Named libraries can alternatively be put into a separate `mod` folder.
    - Libraries in the `mod` folder can only be loaded by `using` statements
    - But their code should be findable with a simple ved command.

## Alternatives

Abbreviated versions are available for common scenarios. The most important of which are:

```
;;; Performs the base load i.e. without any additional libraries.
;;; This is useful when the users's $poplib/init.p registers the packages previously
using [PACKAGE];

;;; For example.
using [tinyglobe gospl];
```

In addition you may just want to register a path with a package:

```
[popracer].pop_package_origin <- 'https://github.com/getpoplog/popracer;
```


## Package paths

A package name is a list of words which are separated by dots. The most specific name comes first and the most general name comes last (same as domain names).

```
[gospl].pop_package_origin = 'https://github.com/sfkleach/gospl';
using ctbrackets from [pop11 gospl];
```

In this scenario, each step on the path is a package that includes a registry file that describes where the next packages are to be found. Typically the registry is expected to be a JSON file that maps names into URLs.

## Local file paths

Although you can use a file based URL (e.g. `file:///usr/local/poplog/poplocal/`) it is more useful to explicitly load from a path. This allows relative paths and also performs the expansion of environment variables.

```
[PACKAGE].pop_package_origin = FILE_PATH;
``` 


