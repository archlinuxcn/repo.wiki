# nvchecker usage
## Introduction
[nvchecker](https://github.com/lilydjwg/nvchecker) developed by [lilydjwg](https://github.com/lilydjwg), is an easy-to-use tool to check if a new version of software has been released. Package Maintainers, I (Stephen Zhang / zsrkmyn) recommend you all use this tool to keep your packages in the repo up to date by finding which of them have new versions available.
## About nvchecker
1. Project Home: [https://github.com/lilydjwg/nvchecker](https://github.com/lilydjwg/nvchecker) 
1. Project Documentation: [https://github.com/lilydjwg/nvchecker/blob/master/README.rst](https://github.com/lilydjwg/nvchecker/blob/master/README.rst)
1. Installation: It is available as nvchecker-git in [our repo](https://github.com/archlinuxcn/repo/tree/master/nvchecker-git) and the [AUR](https://aur.archlinux.org/packages/nvchecker-git). The following optional dependencies are recommended for access to HTTP and other repo types: python-pycurl, mercurial, git.

## Abbreviated Instructions
### Version Source Files
In the repo, there is a configuration file, [nvchecker.ini](https://github.com/archlinuxcn/repo/blob/master/nvchecker.ini), listing version sources for repo packages.  When using [Lilac](https://github.com/archlinuxcn/lilac), nvchecker will be fed version-source information from this file for each package that has a `lilac.py` to determine whether it needs to be updated. However, nvchecker.ini can be used when running nvchecker manually. But you may want to only keep your interesting records in `nvchecker.ini` before doing so.

### Keep the configuration file in sync with the repo
Each record in the configuration file, [nvchecker.ini](https://github.com/archlinuxcn/repo/blob/master/nvchecker.ini), contains a package name (in square brackets) with information telling nvchecker how to determine the current version of that package, and is listed under the package maintainer's name. So, every time you add a new package to the repo, you should also add a corresponding record to this configuration file, under your name. **If your name is not already in the configuration file, add it**, being careful to use the following format: `# Your Name <e-mailaddr @ domain> {{{1`. **Make sure to add the final** `{{{1`, so that vim will fold configuration records by name. Whether you should remove the configuration record when you remove the package from the repo depends on the complexity of the record.

Most records in [nvchecker.ini](https://github.com/archlinuxcn/repo/blob/master/nvchecker.ini) just have "aur =" as the configuration option under the package name because finding the latest version in the AUR is the default (blank) configuration. Such a simple record should be deleted when you remove the package from the repo. Other repo types can have complicated configuration information though, like URL, regex, shell command, git location and branch, etc. Rather than deleting complicated records, you should just comment them out for possible future use.

For detailed information about the options you can enter in each record of the configuration file according to repo type, read [Version Source Files](https://github.com/lilydjwg/nvchecker#version-source-files)

### How to check if the repo packages are up to date
If you look at [nvchecker.ini](https://github.com/archlinuxcn/repo/blob/master/nvchecker.ini), you'll see that it is configured to find the old version info (listing what version of each package is currently in the repo) in a file named `old_ver.txt`, and to put the new version info into a file named `new_ver.txt` containing the latest versions available for those packages. Both files are expected to be found in the same directory as nvchecker.ini since no path is specified.

1. ***Generate old_ver.txt*** Switch to your repo directory cloned from our github repo (`cd ~/repo`, for example), and simply use `pacman -Sl archlinuxcn | awk '{print $ 2, $ 3}'> old_ver.txt` to generate `old_ver.txt`. Please note that, unfortunately, some version information generated this way will not be in the same format detected by nvchecker. This package, nvchecker-git, is a good example of this issue.  In `old_ver.txt`, it's currently listed as `nvchecker-git v0.3.r33.g82c85f0-1` but in checking for the version on github, nvchecker just detected the date part and put that in `new_ver.txt` as `nvchecker-git 20141103`. There's no obvious way to tell if that's a new version or not.

1. ***Generate new_ver.txt*** with `nvchecker nvchecker.ini` (again from your local copy of our repo directory).

1. ***Generate a list of packages that have newer versions available*** with `nvcmp nvchecker.ini`. The previously mentioned issue where some version information is not in the same format will be obvious in this listing. For example, nvchecker-git currently shows up in the list of packages that have an update available as `nvchecker-git v0.3.r33.g82c85f0-1 -> 20141103`.

1. ***Update old_ver.txt*** with `nvtake nvchecker.ini <package that you just updated>`. This will copy the version information for that package from `new_ver.txt` into `old_ver.txt`, making it so that it won't be listed again if you repeat the previous step to see what packages are left to be updated. Note that I (Stephen Zhang / zsrkmyn) have added both `old_ver.txt` and `new_ver.txt` to our repo `.gitignore` so that those files won't be added to our repo. To avoid mistakes, it is recommended to just repeat the first step to regenerate `old_ver.txt` after updating a package instead of using `nvtake...`.
