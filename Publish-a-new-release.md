## Instructions
1. Create a branch, diverging from current `develop`. Its typical name is `release-x.y.z`.
1. Create a pull request from branch `release-x.y.z`.
1. Merge `release-x.y.z` to `master`.
1. Merge `release-x.y.z` to `develop`.
1. Delete `release-x.y.z`.
1. Put tag `x.y.z` to current `master`.
1. Perform `cargo publish` on `x.y.z`.

# Old instructions (<= 0.13.1)
The following instructions took place until frugalos 0.13.1.

## Instructions

1. Edit files.
2. Commit your changes to git.
3. Tag the commit as a version format of semantic versioning like `0.8.3`.
4. Push the tag to GitHub.

You can check your new release on https://github.com/frugalos/frugalos/releases.

## Example

Here is an example of the workflow:

```console
$ vim /path/to/file.rs

edit something...

$ git add .
$ git commit -m 'Support something'
$ git tag 0.9.1
$ git push origin master --tags
```