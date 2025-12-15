The following instructions will guide you through installing git-flow LBEM Edition on various platforms.


The recommended installation methods are via [Homebrew (macOS & Linux)](#homebrew-macos--linux) or the [Installer Script](#installer-script).
# Homebrew (macOS & Linux)

The easiest way to install git-flow LBEM Edition is via [Homebrew](https://brew.sh/).
```shell
# Tap the LBEM-CH Homebrew repository
brew tap LBEM-CH/homebrew-gitflow-lbem

# Install git-flow-lbem
brew install git-flow-lbem
```

To upgrade to the latest version:
```shell
brew update
brew upgrade git-flow-lbem
```

For the development version:
```shell
brew install git-flow-lbem --HEAD
```

**Note:** Homebrew works on both macOS (including Apple Silicon Macs) and Linux via [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux).

# Installer Script

Quick one-line installation using the automated installer:

**Stable release:**
```shell
wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install stable; rm gitflow-installer.sh
```

Or using curl:
```shell
curl -sL https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh | sudo bash -s install stable
```

**Development release:**
```shell
wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install develop; rm gitflow-installer.sh
```

Or using curl:
```shell
curl -sL https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh | sudo bash -s install develop
```

---

# Manual Installation

```shell
git clone https://github.com/LBEM-CH/gitflow-lbem.git
cd gitflow-lbem
sudo make install
```

By default, git-flow will be installed in `/usr/local/bin`. To change the installation prefix:
```shell
sudo make prefix=/opt/local install
```

## Post-installation Setup
git-flow depends on GNU `getopt`. 


<details>

<summary>Instructions for Linux</summary>

Most Linux distributions come with GNU `getopt` pre-installed. You can verify this by running
```shell
getopt --version
``` 
If it's not installed, use your package manager to install the `util-linux` package:
- **Debian/Ubuntu:** `sudo apt-get install util-linux`
- **Fedora/RHEL/CentOS:** `sudo yum install util-linux` or `sudo dnf install util-linux`
- **Arch Linux:** `sudo pacman -S util-linux`
- **Alpine Linux:** `sudo apk add util-linux`
</details>


<details>

<summary>Instructions for MacOS</summary>

You need to install and configure GNU getopt:
1. Install GNU getopt via Homebrew:
   ```shell
   brew install gnu-getopt
   ```
2. Create `~/.gitflow_export` with the following content:
   ```shell
   export FLAGS_GETOPT_CMD="$(brew --prefix gnu-getopt)/bin/getopt"
   ```
3. Source this file in your shell configuration (`~/.zshrc` or `~/.bash_profile`):
   ```shell
   [ -f ~/.gitflow_export ] && source ~/.gitflow_export
   ```
</details>


---

# Other Platforms

For installation instructions on **BSD systems**, **Windows**, and other platforms, please refer to the [gitflow-cjs Installation Wiki](https://github.com/CJ-Systems/gitflow-cjs/wiki/Installation). The installation process is identical—just replace `CJ-Systems/gitflow-cjs` with `LBEM-CH/gitflow-lbem` in the clone URLs.


---

# Verification & Initialization

After installation, you can check the installed version by running:
```shell
git flow version
# Should output something like: X.X.X-lbem.X
```

To initialize git-flow in your repository, run:
```Shell
cd your-repo
git flow init
```

For shell completion (bash/zsh/fish), install [gitflow-lbem-completion](https://github.com/LBEM-CH/gitflow-lbem-completion).

---

# Troubleshooting

## GNU getopt Requirement

git-flow requires GNU `getopt`, which differs from the BSD `getopt` on macOS.

### Checking Your getopt Version
```shell
getopt --version
```
If this returns an error or shows a BSD version, you need to install GNU getopt.

### Common Issues

**"flags: FATAL unable to determine getopt version"**
- Install GNU getopt (see platform-specific instructions above)
- On macOS with manual installation, ensure `FLAGS_GETOPT_CMD` is set correctly

**Command not found after installation**
- Ensure `/usr/local/bin` (or your custom prefix) is in your `PATH`
- Try running `hash -r` to refresh your shell's command cache
- Restart your terminal

**Conflicts with other git-flow versions**
- git-flow-lbem conflicts with git-flow, git-flow-avh, and git-flow-cjs
- Uninstall other versions before installing LBEM edition

