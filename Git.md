## Git Hooks

To avoid git hooks. means avoid Husky:  

`git commit --no-verify` and `git push --no-verify` should work


## Git tags

Create a tag and push. before you should be in the commit or branch where you want the tag.
```bash
$> git tag -a v1.2.2 -m "new patch version from v1.2.1 to v1.2.2"
$> git push origin v1.2.2
$> git tag -l
```

## Git pull submodules

one of

```bash
git submodule update --init --recursive
git submodule update --recursive --remote
git pull --recurse-submodules
```
