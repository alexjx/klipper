# alexjx Klipper fork

This fork maintains two long-lived branches:

- `upstream` (recommended) tracks current Klipper upstream and carries
  the local toolchanger-related changes. Future upstream updates are merged
  and validated here.
- `master` is the legacy fork retained for existing installations and
  rollback. It does not receive regular upstream updates.

Use `upstream` for new installations and future upgrades. Existing
`master` installations may remain on that branch until they are ready to
migrate. KTCC remains an external installation and is not a Git submodule of
this repository.

## Upstream Klipper

Welcome to the Klipper project!

[![Klipper](docs/img/klipper-logo-small.png)](https://www.klipper3d.org/)

https://www.klipper3d.org/

The Klipper firmware controls 3d-Printers. It combines the power of a
general purpose computer with one or more micro-controllers. See the
[features document](https://www.klipper3d.org/Features.html) for more
information on why you should use the Klipper software.

Start by [installing Klipper software](https://www.klipper3d.org/Installation.html).

Klipper software is Free Software. See the [license](COPYING) or read
the [documentation](https://www.klipper3d.org/Overview.html). We
depend on the generous support from our
[sponsors](https://www.klipper3d.org/Sponsors.html).
