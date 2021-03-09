### Creating a Package Directory
To build a package, you need to place all the package files (code, data, documentation, etc.) inside a single directory. You can create an appropriate directory structure using R function package.skeleton:
```
package.skeleton(name = "anRpackage", list,
                 environment = .GlobalEnv,
                 path = ".", force = FALSE, namespace = FALSE,
                 code_files = character())
```
| Argument    | Description                                                                                        | Default      |
|-------------|----------------------------------------------------------------------------------------------------|--------------|
| name        | A character value specifying a name for the new package.                                           | "anRpackage" |
| list        | A character vector containing names of R objects to add to the package.                            |              |
| environment | The environment in which to evaluate list.                                                         | .GlobalEnv   |
| path        | A character vector specifying the path in the file system.                                         | "."          |
| force       | A Boolean value specifying whether to overwrite files, if a directory name already exists at path. | FALSE        |
| namespace   | A Boolean value specifying whether to add a namespace to the package.                              | FALSE        |
| code_files  | A character vector specifying the paths of files containing R code                                 | character()  |

Building the Package
```
$ R CMD check anRpackage
```

```
$ R CMD build anRpackage
```