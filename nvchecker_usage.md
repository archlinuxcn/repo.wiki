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

