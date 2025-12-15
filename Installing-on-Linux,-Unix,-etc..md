# Installing on Linux, Unix, etc.

## Homebrew (Linuxbrew)

After installing [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux), you can install git-flow LBEM Edition using:

```bash
# Tap the LBEM-CH Homebrew repository
brew tap LBEM-CH/homebrew-gitflow-lbem
# Install git-flow-lbem
brew install git-flow-lbem
```

To upgrade to the latest version:
```bash
brew update
brew upgrade git-flow-lbem
```

For the development version:
```bash
brew install git-flow-lbem --HEAD
```


---
## Manual Installation (LBEM Edition)

Under *nix, the easiest way to install git-flow LBEM Edition:

### Using the installer script

For the develop version:

	$ wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install develop; rm gitflow-installer.sh

Option for `cURL` downloading:

	$ curl --silent --location https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh --output ./gitflow-installer.sh

For the stable release:

	$ wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install stable; rm gitflow-installer.sh

### Manual clone

	$ git clone https://github.com/LBEM-CH/gitflow-lbem.git
	$ cd gitflow-lbem
	$ sudo make install
