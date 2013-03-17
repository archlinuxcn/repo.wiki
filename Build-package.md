We use Arch official packaging tool `devtools' for automatically package build.

1. Login to build server with your identity information, and clone this repo in your home directory.
2. Change Directory to every PKGBUILD dir and execute `sudo /usr/bin/extra-i686-build` for i686 and `sudo /usr/bin/extra-x86_64-build` for x86_64 package build. 'tmux' is recommended for keep session alive and you can attach to it and continue work if you got broken pipe.
3. After finished package build, this tool will check your PKGBUID and print errors and warnings, please take this only as consulation.
4. Move completed packages to corresponding repo directory under your home directory.

* If your package depends on package package-name-0.1.1-1-i686.pkg.tar.xz that have not yet included in official repository, please download package-name-0.1.1-1-i686.pkg.tar.xz to PKGBUILD directory and run `sudo extra-i686-build -- -I package-name-0.1.1-1-i686.pkg.tar.xz` to build your i686 package. Same as x86_64 architecture.