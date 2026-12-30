# bfind_up

A Blood library that finds files and directories with a given name. It searches a directory first and then each parent, for example to find the `package.blood` or `.git` that a path belongs to.

## Install

```sh
blood pkg add github:ueberBrot/bfind_up@v0.0.1 --caps Fs
```

The library needs only the `Fs` capability and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood). It searches from the folder `examples` and finds the manifest in the folder above.

```blood
namespace examples.basic

test "find the package manifest above this folder" {
    provide { std.sys.Host } {
        match bfind_up.find(["package.blood"], "examples", kind: .File)? {
            .Some(path) => assert path.ends_with("/package.blood"),
            .None => assert false,
        }
    }
}
```

## Behavior

```blood
pub fn find(names: [str], start: str, options: Options = .{}) -> Option<str>
    needs { std.sys.Fs }
    fails { Error, std.sys.IoError }

pub fn find_all(names: [str], start: str, options: Options = .{}) -> Vec<str>
    needs { std.sys.Fs }
    fails { Error, std.sys.IoError }
```

- `find` returns the nearest match. If one directory has several matches, the name that comes first in `names` wins.
- `find_all` returns every match, for example all config files that apply to a directory. The order is the same: nearest directory first, then the order of `names`.
- `kind` is `.File`, `.Dir` or `.Either`. The default is `.Either`.
- `stop` is the last directory to search, and it is searched too. It must be the first searched directory or one of its parents. Otherwise, also if it does not exist, the call fails with `Error.StopOutside`. If `stop` can't be resolved, the call fails with the filesystem error. Without `stop`, the search ends at the filesystem root.
- `.None` or an empty `Vec` means that nothing matched. A filesystem error, such as a directory without permission or a name that is too long, fails with `IoError` and ends the search. `find_all` then returns no matches, also if it found some before the error.
- `start` can be relative to the working directory. If it is a file, the search begins in the directory that contains it. If it does not exist, the call fails with `NotFound`, or with `NotDir` if its path uses a file as a directory.
- The result is an absolute path. Symlinks in `start` and `stop` are resolved first, so the search follows the real parents.
- A symlink can match. It counts as the file or directory that it points to, and the result is the path of the link. A dangling link does not match, and a symlink loop is an error.
- A name can have several parts, such as `.config/app.toml`. A name can't be empty or absolute, and it can't have a `.` or `..` part or a NUL byte. On Windows, it can't have `\` or `:` either. A name that breaks a rule fails before the search. Windows also refuses a part that ends with `.` or a space, and then the search fails with `Invalid`, unless `start` is a `\\?\` path.
- `stop` is compared as text. On a filesystem that ignores case or Unicode normalization, spell `start` and `stop` the same way.
- If `names` lists a name twice, `find_all` returns its matches twice. Two spellings of one file do the same on a filesystem that ignores case.
- `start` and `stop` are resolved as UTF-8. If the working directory or a symlink on the way is not UTF-8, the call can fail with `Invalid`. A NUL byte in `start` or `stop` also gives `Invalid`.

A wrong argument fails with `Error`, and a problem in the filesystem fails with `std.sys.IoError`. Catch each type in its own arm to print it, because an error that leaves `main` shows only its type. The message of `Error` says which name is wrong and where, but it does not repeat the name:

```text
names[0] has a `.` or `..` part at byte 0; a name must be a path below the searched directory
```

## License

[ISC](LICENSE)
