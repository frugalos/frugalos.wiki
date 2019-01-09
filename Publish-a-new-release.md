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