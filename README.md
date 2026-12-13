# Akev packages

The signed apt and dnf repositories for [Akev](https://akev.dev), served by GitHub Pages as
**https://packages.akev.dev**.

Don't edit the `gh-pages` branch by hand. The [publish workflow](https://github.com/akevdev/akev/blob/main/.github/workflows/publish.yml)
in [akevdev/akev](https://github.com/akevdev/akev) rebuilds it whenever a release is published:
it holds the packages of the last three releases, tested before each deploy, as a single
force-pushed commit. How it works, and how to change it:
[docs/RELEASING.md](https://github.com/akevdev/akev/blob/main/docs/RELEASING.md#the-publish-workflow).

## Install

The repositories start with Akev 0.1.4.

Debian, Ubuntu and derivatives:

```sh
curl -fsSL https://packages.akev.dev/akev.gpg | sudo tee /usr/share/keyrings/akev.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/akev.gpg] https://packages.akev.dev/apt stable main" |
  sudo tee /etc/apt/sources.list.d/akev.list
sudo apt update && sudo apt install akev
```

Fedora, RHEL and derivatives:

```sh
sudo curl -fsSLo /etc/yum.repos.d/akev.repo https://packages.akev.dev/rpm/akev.repo
sudo dnf install akev
```

The package is the Akev desktop app, for x64 and Arm64.

## Signing key

The repositories and every `.rpm` are signed with `Akev Packages <support@akev.dev>`:

```
59F4 3832 B047 F454 381B  5F66 0BB7 B4B9 E1F9 D463
```

Check it with `gpg --show-keys /usr/share/keyrings/akev.gpg`.

Problems: [akevdev/akev issues](https://github.com/akevdev/akev/issues).
