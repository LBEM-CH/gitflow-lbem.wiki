# Installing on Linux, Unix, etc.

## Ubuntu

* **Ubuntu 18.04+**: git-flow AVH edition is packaged with Ubuntu. For the base version:
    ```
    $ sudo apt-get install git-flow
    ```

* For the LBEM Edition with additional features (sync, propose, etc.), use the manual installation below.

**NOTE:** The official Ubuntu repositories contain older versions of git-flow. For the latest LBEM Edition features, please use the manual installation.

## Arch Linux (AUR)

gitflow-cjs has been packaged and uploaded to the [AUR](https://aur.archlinux.org/packages/gitflow-cjs). For the base CJS version:
```
$ yay -S gitflow-cjs
```
```
$ paru -S gitflow-cjs
```

For the LBEM Edition, use the manual installation below.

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
