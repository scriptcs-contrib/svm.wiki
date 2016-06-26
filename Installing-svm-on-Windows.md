## Prerequisites

`.NET 4.5` is the minimum requirement for `scriptcs` and `PowerShell 4` is a minimum requirement for the PowerShell based `svm` installers. 

## Install

Run the following command in a _**Command Prompt**_. This does _**NOT**_ require the user to be an `Administrator`.

```Batchfile
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/scriptcs-contrib/svm/master/install/installer.ps1'))" && SET PATH=%USERPROFILE%\.svm\bin\;%USERPROFILE%\.svm\shims\;%PATH%
```

This will download the _**PowerShell**_ based [installer](https://github.com/scriptcs-contrib/svm/blob/master/install/installer.ps1), execute the installer using _**PowerShell**_ and set the _**PATH**_ correctly in the _**Command Prompt**_ to allow you to start using svm right away.

svm will be installed to `%USERPROFILE%\.svm`. Example: `C:\Users\Paul\.svm`

Type the following in the _**Command Prompt**_ to get started:

```Batchfile
svm help
```

## Previous Versions

svm supports in-place upgrades via the installers. The existing versions and active versions will be left in-place.