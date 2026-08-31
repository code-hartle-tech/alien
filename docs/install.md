# Install

Every way to install Alien. The one-liner at the top of the
[README](../README.md) is the path for almost everyone.

## One line

```sh
curl -fsSL https://alien.hartle.tech/install.sh | sh
```

It detects your distribution, downloads the matching signed package from the
latest GitHub release, installs the system service, loads `acpi_call`, adds you
to the `alien` group and prints the one thing you still have to do: **log out
and back in.**

Piping to a shell is not for everyone. Read it first instead:

```sh
curl -fsSLO https://alien.hartle.tech/install.sh
less install.sh && sh install.sh
```

`sh install.sh --uninstall` reverses everything it did.

## Your distribution's package

Every release attaches native packages. Download from
[the latest release](https://github.com/code-hartle-tech/alien/releases/latest)
and install with your package manager:

```sh
sudo apt install ./alien_*_amd64.deb              # Debian, Ubuntu, Mint
sudo dnf install ./alien-*.x86_64.rpm             # Fedora
sudo pacman -U  ./alien-*-x86_64.pkg.tar.zst      # Arch, Manjaro, EndeavourOS
```

## NixOS — the directly verified path

```nix
{
  inputs.alien.url = "github:code-hartle-tech/alien";

  outputs = { nixpkgs, alien, ... }: {
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        alien.nixosModules.default
        { services.alien = { enable = true; users = [ "alice" ]; }; }
      ];
    };
  };
}
```

Rebuild, then log out and back in so the `alien` group reaches your session.

## Flatpak, Snap and Docker

Flatpak and Snap ship the **frontends only**. The daemon needs `/proc/acpi/call`
and cannot live in a sandbox at any privilege level, so install a native package
first — then use the sandboxed GUI against it if you prefer.

```sh
flatpak install --bundle tech.hartle.Alien-*.flatpak
sudo snap install --dangerous alien_*_amd64.snap
docker run --rm --privileged ghcr.io/code-hartle-tech/alien:latest status
```

Docker is for CI and headless one-shots, not the desktop. See
[`packaging/`](../packaging/README.md).

## Build from source

```sh
git clone https://github.com/code-hartle-tech/alien
cd alien/code && cargo build --release --locked --workspace
```

Needs Rust 1.88+. You'll also need the `alien` group, the `acpi_call` kernel
module, the hardened systemd unit and correct socket ownership — don't run a
frontend as root instead.

## After installing

```sh
alien doctor                 # is this machine supported, and what's gated
alien status                 # temperatures, RPM, clocks, power
alien limiters watch 60      # which cap is actually binding
alien fan max                # both fans to maximum
alien fan cpu auto           # one fan to the firmware curve, the other untouched
alien profile apply silent   # named profile
alien gamesync begin performance   # apply with a crash-safe restore
```

`alien-gui` for the desktop app · `alien-tui` over SSH · `alien --help` for
everything.

### Over SSH

No desktop, no X, no forwarding. `alien-tui` is the whole dashboard in a
terminal — the same daemon, the same telemetry, the same 1 Hz refresh — so a
headless machine or a locked-down session is not a downgrade.

```sh
ssh gaming-laptop alien-tui     # the dashboard, from anywhere
ssh gaming-laptop alien json    # or machine-readable, for your own scripts
```

## Safety

Alien exposes no arbitrary WMI passthrough and no raw embedded-controller
access. Every request passes an allowlist of characterised operations with
exact payload shapes. Membership of the `alien` group is real hardware
authority — grant it deliberately. See [SECURITY.md](../SECURITY.md).
