# Installing and moving a dotcop configuration package.
**Written for**:
```yaml
dotcop: 
  version: '0.1.7'
  db_version: '0.1.1'
  maintainer: 'Aron Tinkl'
```

**Prerequisites**: 
- You have an installation of dotcop from a valid source (see: [Installing Dotcop](PLACEHOLDER_URL_installation-guide]))
- You have a local folder with a compatible configuration package that you wish to install. (see: [Creating your configuration package](https://github.com/Aron22563/Dotcop/wiki#creating-your-configuration-package)

1. Move your package (named: <user>__<pkgname>__<version>) into your [`package_path`](https://github.com/Aron22563/dotcop/blob/main/conf/dotcop.yaml#L3).
2. Create a database entry inside of the [`dotcop_database`](https://github.com/Aron22563/dotcop/blob/main/conf/dotcop.yaml#L4). For more information check the [Package Database Reference](PLACEHOLDER_URL[package-db-reference])
```yaml
packages:
  '@<user>/<pkgname>:<version>':
    folder: '<user>__<pkgname>__<version>'
    source: '<optional source url>'
    status: 'inactive'
```
3. Activate your package using: 
```bash
dotcop activate @<user>/<pkgname>:<version>
``` 
