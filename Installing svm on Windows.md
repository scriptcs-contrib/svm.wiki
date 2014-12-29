## Install

Run the following command in a _**Command Prompt**_. This does _**NOT**_ require the user to be an `Administrator`.

```Batchfile
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/install/installer.ps1'))" && SET PATH=%HOME%\.svm\bin\;%HOME%\.svm\shims\;%PATH%
```

This will download the _**PowerShell**_ based [installer](https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/install/installer.ps1), execute the installer using _**PowerShell**_ and set the _**PATH**_ correctly in the _**Command Prompt**_ to allow you to start using svm right away.

svm will be installed to `%HOME%\.svm`. Example: `C:\Users\Paul\.svm`

Type the following in the _**Command Prompt**_ to get started:

```Batchfile
svm help
```

## Previous Versions

Currently, svm does not support in-place upgrades. You will have to delete the previous version at `%HOME%\.svm` before running the installer again.

In-place upgrades are on the roadmap.