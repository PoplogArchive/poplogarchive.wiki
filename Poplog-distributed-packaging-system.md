# The Vision

The GOSPL collection outlined the structure of a "project" as a folder that has the following structure:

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







