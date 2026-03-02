Welcome to the dotcop wiki!
Dotcop is a Linux configuration file management system written in Python. 
> [!WARNING]
> This project is still in an early development phase. The wiki and the project itself might be unstable at any point in time until a 1.0 release.

## Terminology 
1. A **package** describes a directory containing `metadata.yaml`, `files/` identified by a unique triplet of user, package-name and version. For example a folder named user__package-name__version containing metadata about a bash configuration, all related configuration files like .bashrc would be considered a package.
1. A **package state** defines the state a package is in: `active` and `inactive`. An active package has all of its file mapping successfully active on disk. Package states can be viewed using `dotcop status`. All installed packages are by default `inactive` and can be manually activated using the `dotcop activate` command ([Activating your configuration files](https://github.com/Aron22563/dotcop/wiki#activating-your-configuration-files)).
1. The **configuration file** is the central point for configuration. It consists of paths for user configuration of where files, logs and metadata is written. Check out the [Default Configuration](https://github.com/Aron22563/dotcop/blob/main/conf/dotcop.yaml) it can mostly be left untouched.
1. The **package database** contains a metadata collection that holds information about installed packages. All packages must have an entry here, otherwise they are not managed by dotcop. This is a single source of truth and should not be touched manually as that risks breaking package installations.

## Creating your configuration files
1. Create a package folder at [`package_path`](PLACEHOLDER_URL) named `user__pkgname__version`. This convention is enforced, packages not matching this schema will fail to get managed by dotcop. Reason: Multiple users can create configurations for the same pkgname while guaranteeing uniqueness.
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
- Add a yaml directive specifying `name` of the package, `user` that created it with a prefixed `@` and `version`. These have to match the parent foldername. _Note the `---` beginning of a yaml document must be used_
Example: 
```yaml
---
name: 'pkgname'
user: '@user'
version: '1.0.0' 
```
- Add a `files` list of mappings specifying source (`from`) and destination (`to`) of all required configuration files. The `from` field is always read relative to the `files` folder. Specifying these outside of the `files` folder leads to undefined behavior.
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
1. Use the `activate` command with the package name to activate. This symlinks all files specified in the package `metadata.yaml` from source to destination. Activation fails if the destination file already exists. (This is adressed in [Issue](PLACEHOLDER_URL))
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