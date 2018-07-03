```bash
> rpo --help

  Usage: rpo [options] [command]

  Options:

    -V, --version            output the version number
    -h, --help               output usage information

  Commands:

    init [options]
    settings|edit [options]
    add [options] <file>
    remove [options] <file>
    sign
```
```bash
> rpo init --help

  Usage: init [options]

  Options:

    -s, --sign  Sign Release using GPG
    -h, --help  output usage information
```
```bash
> rpo settings --help

  Usage: settings|edit [options]

  Options:

    -s, --sign  Sign Release using GPG
    -h, --help  output usage information
```
```bash
> rpo add --help

  Usage: add [options] <file>

  Options:

    -d, --disable-bzip  Disable Bzip2 for Packages
    -h, --help          output usage information
```
```bash
> rpo remove --help

  Usage: remove [options] <file>

  Options:

    -d, --disable-bzip  Disable Bzip2 for Packages
    -h, --help          output usage information
```
```bash
> rpo sign --help

  Usage: sign [options]

  Options:

    -h, --help  output usage information
```