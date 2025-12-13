<div align="center">

# asdf-miren [![Build](https://github.com/daveadams/asdf-miren/actions/workflows/build.yml/badge.svg)](https://github.com/daveadams/asdf-miren/actions/workflows/build.yml) [![Lint](https://github.com/daveadams/asdf-miren/actions/workflows/lint.yml/badge.svg)](https://github.com/daveadams/asdf-miren/actions/workflows/lint.yml)

[miren](https://miren.md) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add miren
# or
asdf plugin add miren https://github.com/daveadams/asdf-miren.git
```

miren:

```shell
# Show all installable versions
asdf list-all miren

# Install specific version
asdf install miren latest

# Set a version globally (on your ~/.tool-versions file)
asdf global miren latest

# Now miren commands are available
miren --version
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/daveadams/asdf-miren/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [David Adams](https://github.com/daveadams/)
