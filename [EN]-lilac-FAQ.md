# lilac packaging FAQ

### Q: How can I access the full lilac packaging log?

lilac log is store at `/home/lilydjwg/.lilac/` on the archlinuxcn build machine. There are two type of log available:

* `build.log`: The full-sized result log of packaging. You can get the status , timestamp and package duration from this log.
* `log/<TIMESTAMP>`: These log files contain elaborate information of the lilac packaging process. It contains detailed error log, the result of dependency resolution, etc. These files are named in timestamp format. E.g: 2018-11-10T09:13:01 stands for a the log of packaging job which starts at 2018-11-10 09:13:01 (UTC+8).

### Q: My package failed to build, Why doesn't lilac retry it?
Many packages fail to be built because of inconsistent PKGBUILD/lilac configuration. If maintainer doesn't manually fix the configuration bug, repackaging these packages is not only useless, but also wasting resource of build machine. Therefore lilac won't rebuild a failed package util a new commit of the package is pushed to repo. For maintainers, you need to manually update the package (e.g bump pkgrel, modify lilac.py) to trigger a rebuild. Then your package will be built in the next lilac job cycle.

### Q: How can I make changes to PKGBUILD from the upstream(e.g AUR) before the package phase?
You need to use a customized `pre-build` function, You can modify PKGBUID in the `pre_build` with `sed` or lilac built-in `edit_file` function as recommended by archlinuxcn community.
Examples can be found with command `git grep edit_file`. `lines` is used for scanning in the PKGBUILD, and `print` is used for writing to PKGBUILD. Refer to archlinuxcn/repo for more information.

### Q: Can I run lilac locally on my machine?
It's not recommended to run the full lilac build on your local machine, however you can run lilac on single packages locally. Configuration of lilac can be found at [archlinuxcn/lilac](https://github.com/archlinuxcn/lilac/blob/master/usage.rst). The following are some precautions:
* `single_main` accepts the first argument as `build_prefix`, and the default parameter is `makepkg`. If you want to use other build prefix such as `extra-x86_64-build`. You need to explicitly pass the arugment to `single_main`
* `single_main` won't perform any dependcy resolution, thus if dependency are declared in lilac.py / lilac.yaml, your package will fail the local build.

 

