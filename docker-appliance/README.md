# Docker Appliance

> Download a package, install it, use it. Docker or Podman keep
> working under the hood; the user does not administer images,
> networks, volumes and commands by hand.

A packaging and installation concept for applications made of one
or more containers: the package carries or references images,
configuration, scripts, metadata, documentation and persistence
rules. An installer prepares the environment and a manager offers
simple day-to-day operations.

## Desired experience

1. The person downloads a package.
2. Opens the installer.
3. Chooses essential options, such as data directory and ports.
4. The installer checks prerequisites and prepares the environment.
5. Images and configuration are installed.
6. Services are started and verified.
7. The person gets a confirmation and a button to open the app.

## Components

- **Packager** - gathers OCI images, manifest, configuration,
  scripts, documentation and integrity checks.
- **Installer** - checks requirements, detects Docker/Podman,
  imports images, creates volumes and networks.
- **Manager** - start, stop, restart, update, service state.
- **Verifier** - health checks: process, port, connections, app response.
- **Recovery** - backup, restore, migration to another machine.
- **Interface** - simple operations and useful messages.

## Example

A ready PHP + Apache + MySQL environment: Apache/PHP serves the
application, MySQL initializes its own database and user, the
internal network lets the app reach the database by service name
without exposing it, and data persists in volumes separate from
the images. First installation is distinguished from restarts;
schema updates are controlled and backed up.

## Safety

- Immutable images separate from persistent data.
- No real passwords in the package; credentials per installation.
- Database not exposed publicly by default.
- Testable backup and restore, not just an export button.
- Signatures or hashes verified for artifacts.
- Uninstall says clearly what happens to the data.

## Guiding principle

> Complexity should exist where it is necessary, not where it
> is inconvenient for the user.

Ease of use does not mean hiding how it works. It means offering
simplicity without taking control from whoever wants to
understand. Docker is excellent; it only fails at being a
program a person clicks, installs, and it is ready.

Status: conceptual proposal v0.1, not implemented software.
Start as a thin layer over existing tools; only build a new
runtime if Docker/Podman cannot meet a concrete need.
