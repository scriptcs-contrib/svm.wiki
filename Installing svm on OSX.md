## Prerequisites

Mono is required. Download and install the latest version as an OSX Package (.pkg) from:

```
http://www.mono-project.com/download/#download-mac
```

## Install

Run the following command in a _**terminal**_. This does _**NOT**_ require the user to be `root`.

```Shell
bash <(curl -s https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/install/installer.sh) && export PATH="$HOME/.svm/bin:$HOME/.svm/shims/:$PATH"
```

This will download the _**bash**_ based installer, execute the [installer](https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/install/installer.sh) using _**bash**_ and set the _**PATH**_ correctly in the _**terminal**_ to allow you to start using svm right away.

svm will be installed to `$HOME/.svm`. Example: `~/paul/.svm`

Type the following in the _**terminal**_ to get started:

```Shell
svm help
```

## Previous Versions

Currently, svm does not support in-place upgrades. You will have to delete the previous version at `$HOME/.svm` before running the installer again.

In-place upgrades are on the roadmap.