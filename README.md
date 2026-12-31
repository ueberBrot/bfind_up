# bfind_up

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bfind_up.svg)](https://bloodpkg.org/pkg/ueberbrot/bfind_up/)

A Blood library that finds files and directories by name in a directory and its parents, for example the `package.blood` or `.git` that a path belongs to.

> [!WARNING]
> **Do not use `bfind_up` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bfind_up`.

## Install

```sh
blood pkg add github:ueberBrot/bfind_up@v0.0.2 --caps Fs
```

You need Blood 0.0.28. The library has no dependencies and needs only the capability `Fs`. It is tested on macOS and Linux, but not on Windows.

## Example

```blood
namespace examples.basic

test "find the package manifest above this folder" {
    provide { std.sys.Host } {
        let assert .Some(path) = bfind_up.find(["package.blood"], "src/examples", kind: .File)?
        assert path.ends_with("/package.blood")
    }
}
```

## Search

```blood
pub fn find(names: [str], start: str, options: Options = .{}) -> Option<str>
    needs { std.sys.Fs }
    fails { Error, std.sys.IoError }

pub fn find_all(names: [str], start: str, options: Options = .{}) -> Vec<str>
    needs { std.sys.Fs }
    fails { Error, std.sys.IoError }
```

`find` returns the nearest match, and `find_all` returns every match, nearest first. Within one directory, the order of `names` counts. The paths are absolute.

| Option | Default | Meaning |
|---|---|---|
| `kind` | `.Either` | Match a `.File`, a `.Dir` or `.Either` |
| `stop` | `.None` | The last directory to search. Without it, the search ends at the filesystem root. |

- `start` can be relative to the working directory. If it is a file, the search begins in its directory.
- `stop` must be the first searched directory or one of its parents. Spell `start` and `stop` the same way, because they are compared as text.
- A name can have several parts, such as `.config/app.toml`. Each part must have text, so an empty name, `/a`, `a/` and `a//b` are errors. A part cannot be `.` or `..`, and a name cannot contain a NUL byte. On Windows, `\` and `:` are not allowed either.
- Symlinks in `start` and `stop` are resolved first, so the search follows the real parents.
- A symlink matches as the file or directory that it points to. The result is the path of the link. A dangling link does not match.

## Errors

- `Error`: `EmptyPart`, `DotPart` or `BadByte` for a name that breaks a rule, and `StopOutside` for such a `stop`. For a name, the message says which one and where.
- `std.sys.IoError`: a problem in the filesystem, such as `NotFound` for a missing `start`, or `Denied`. It ends the search. `find_all` then returns nothing, also if it already found matches.

If nothing matches, the result is `.None` or an empty `Vec`.

## License

[ISC](LICENSE)
