Welcome to the vcsh-modules wiki!

This project is intended for improving support of git submodules in [vcsh](https://github.com/RichiH/vcsh).

Short usage instructions:
```bash
# get config files (assumes that those are in $HOME/.config/vcsh)
vcsh clone https://github.com/lierdakil/vcsh-modules.git vcsh-modules
vcsh repo submodule add ...
vcsh repo submodule update --init --recursive
```

Note that this uses `~/.config/vcsh/config` file to set up some environment variables, so you'll have to patch-in your own config if you have one.

~~It works by monkey-patching `git-submodules` in-memory. This approach proves to be robust and stable enough to use.~~
~~Recent git versions use a binary file called `git-submodule--helper`, so I had to switch to LD_PRELOAD hook. It will be automatically built with `gcc` in PATH (if any). If you don't have one, install it.~~

~~Git versions at least since 2.14 changed it up again. Now I have to juggle symlinks, which works most of the time, but git sure doesn't make it easy. For now, try using `symlink-substitution` branch if on recent git release and `master` doesn't work.~~

It basically works by juggling hard links. This is probably the most robust, but also the most hacky way to make it work. Since git keeps changing stuff up (as if there's literally zero executive direction in that project...), I've ultimately opted for the option that is least-dependent on git internals.

If you're using [mr](https://github.com/joeyh/myrepos), you may also choose to install add following hook to `[DEFAULT]` section in your `.mrconfig`:

```bash
post_update = vcshrepo=${MR_REPO##*/}; vcshrepo=${vcshrepo%.git}; vcsh $vcshrepo submodule update --init --recursive
```

Also, please note that since vcsh-submodules works by linking/unlinking files in the file system, parallel operations on different repositories are not supported, hence you likely also need

```bash
jobs = 1
```

in your `.mrconfig`

This will automatically update submodules on vcsh repo checkout/update

You may also want to add this repo to mr config:

`$HOME/.config/mr/available.d/vcsh-modules.vcsh`
```
[$HOME/.config/vcsh/repo.d/vcsh-modules.git]
checkout = vcsh clone https://github.com/lierdakil/vcsh-modules.git vcsh-modules
push = :
```