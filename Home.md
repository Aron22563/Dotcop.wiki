Welcome to the dotcop wiki!
Dotcop is a Linux configuration file management system written in Python. 
> [!WARNING]
> This project is still in an early development phase. The wiki and the project itself might be unstable at any point in time until a 1.0 release.

## Terminology 
1. A **package** describes all related data to a single programs configuration. For example a folder containing metadata about a bash configuration and all related configuration files like .bashrc would be considered a package.
1. A **package state** defines the state a package is in: `active` and `inactive`. These can be viewed using `dotcop status`. All installed packages are by default `inactive` and can be manually activated using the `dotcop activate` command.
1. The **configuration file** is the central point for configuration. Check out the [Default Configuration](https://github.com/Aron22563/dotcop/blob/main/conf/dotcop.yaml).
1. The **package database** contains a metadata collection that holds all installed/ managed packages by dotcop.

## Creating your configuration files
1. Create a package folder at [`package_path`](PLACEHOLDER_URL) named `user__pkgname__version`.
Example: 
```bash 
mkdir ~/.local/share/dotcop/packages/user__pkgname__1.0.0
```
2. Move into the package folder at the specified location and create a `metadata.yaml` file and a `files` directory. 
Example: 
```bash 
cd ~/.local/share/dotcop/packages/user__pkgname__1.0.0
touch metadata.yaml
mkdir files
```
3. Create your metadata file 
- Add a yaml directive specifying `name` of the package, `user` that created it with a prefixed `@` and `version`. These should optionally match the parent foldername. 
Example: 
```yaml
---
name: 'pkgname'
user: '@user'
version: '1.0.0' 
```
- Add a `files` list of mappings specifying source (`from`) and destination (`to`) of all required configuration files relative to the `files` folder that was created earlier. 
> [!NOTE]
> Environment variables can be used and not `~`, this is adressed in [Issue](PLACEHOLDER_URL))
Example: 
```yaml
files: 
  - from: '.bashrc'
    to: '$HOME/.bashrc.d/.bashrc'
```
_This would link the file `~/.local/share/dotcop/packages/user__pkgname__1.0.0/files/.bashrc` to `$HOME/.bashrc.d/.bashrc` upon activation_

4. Create your configuration files
- Add all `from` fields from the `metadata.yaml` into the `files` directory and add their content.
Example: 
```bash
touch files/.bashrc 
# Add its file content 
```
Example:
```bash
echo "alias ll='ls -la'" > files/.bashrc
``` 
## Activating your configuration files
1. Use the `activate` command with the package name to activate. This symlinks all files specified in the package `metadata.yaml` from source to destination.
Example: 
```bash 
dotcop activate @user/pkgname:version
```
Example: 
```bash 
dotcop activate @user/pkgname:1.0.0
```

## [Architecture](https://github.com/Aron22563/dotcop/wiki/Architecture)
The architecture section covers the existing functionality and design choices taken along the way.

## [Roadmap](https://github.com/Aron22563/dotcop/wiki/Roadmap)
The Roadmap section covers the current efforts in the implementation and future plans of the applications. This might also cover states of feature branches and reference parts of the Architecture. 