## Prerequisites

Mono is required. It can be built from a tarball on Ubuntu 14.04 as follows:

```Shell
mkdir /tmp/scriptcs
cd /tmp/scriptcs
wget http://origin-download.mono-project.com/sources/mono/mono-3.10.0.tar.bz2 
tar -xjvf mono-3.10.0.tar.bz2
cd mono-3.10.0
sudo apt-get -y install git autoconf libtool automake build-essential mono-devel gettext
./configure --prefix=/usr/local
make
sudo make install
```

The following packages are required: `unzip`, `curl`. Install them on Ubuntu 14.04 as follows:

```Shell
sudo apt-get -y install unzip curl
```

## Install

Run the following command in a _**terminal**_. This does _**NOT**_ require the user to be `root`.

```Shell
bash <(curl -s https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/install/installer.sh) && export PATH="$HOME/.svm/bin:$HOME/.svm/shims/:$PATH"
```

This will download the _**bash**_ based installer, execute the [installer](https://github.com/paulbouwer/scriptcs-svm/blob/master/install/installer.sh) using _**bash**_ and set the _**PATH**_ correctly in the _**terminal**_ to allow you to start using svm right away.

svm will be installed to `$HOME/.svm`. Example: `~/paul/.svm`

Type the following in the _**terminal**_ to get started:

```Shell
svm help
```

## Previous Versions

Currently, svm does not support in-place upgrades. You will have to delete the previous version at `$HOME/.svm` before running the installer again.

In-place upgrades are on the roadmap.