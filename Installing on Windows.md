### Install ###

The easiest way to obtain `svm` is to run the following command in a command prompt. This can be run as a non-Administrator user.

```Batchfile
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/paulbouwer/svm/master/install/installer.ps1'))" && SET PATH=%HOME%\.svm\bin\;%HOME%\.svm\shims\;%PATH%
```

### Start using ###

Type the following in the command prompt to get started:

```Batchfile
svm help
```