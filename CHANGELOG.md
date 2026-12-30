# bfind_up

## 0.0.2

### Patch Changes

- Check the names in `find` and `find_all` without allocating memory. A name of 1 MB of slashes took 16 MB before the search failed.

## 0.0.1

### Patch Changes

- The first release.

  - `find` returns the nearest file or directory with one of the given names, in a directory or its parents.
  - `find_all` returns all of them.
