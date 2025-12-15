# Installation via installer script


Under *nix, the easiest way to install git-flow LBEM Edition:

### Using the installer script

For the develop version:

	$ wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install develop; rm gitflow-installer.sh

Option for `cURL` downloading:

	$ curl --silent --location https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh --output ./gitflow-installer.sh

For the stable release:

	$ wget -q https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install stable; rm gitflow-installer.sh





    ## wget

Even using wget its a one line effort.

### Stable release
    wget --no-check-certificate -q -O - https://github.com/LBEM-CH/gitflow-lbem/raw/develop/contrib/gitflow-installer.sh install stable| sudo bash

### Development release
    wget --no-check-certificate -q -O - https://github.com/LBEM-CH/gitflow-lbem/raw/develop/contrib/gitflow-installer.sh install develop| sudo bash

## curl

wget: command not found?  curl is only two.  (Note that URL is where the above URL currently redirects.)

    curl https://raw.githubusercontent.com/LBEM-CH/gitflow-lbem/develop/contrib/gitflow-installer.sh > gitflow-installer.sh
    chmod a+x gitflow-installer.sh

### Stable release
    curl -sL https://github.com/LBEM-CH/gitflow-lbem/raw/develop/contrib/gitflow-installer.sh | sudo bash -s install stable

### Development release
    curl -sL https://github.com/LBEM-CH/gitflow-lbem/raw/develop/contrib/gitflow-installer.sh | sudo bash -s install develop