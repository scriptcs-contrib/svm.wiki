![svm](https://raw.githubusercontent.com/paulbouwer/scriptcs-svm/master/assets/logo.png)

scriptcs version manager

svm is a cross platform version manager for [scriptcs](http://scriptcs.net/ "scriptcs makes it easy to write and execute C# with a simple text editor.") available on Windows, Mac OS X and Linux. This work and implementation was inspired by [rbenv](https://github.com/sstephenson/rbenv), [rvm](https://github.com/wayneeseguin/rvm), [kvm](https://github.com/aspnet/KRuntime/tree/dev/setup) and [nvm](https://github.com/creationix/nvm).

**Install latest scriptcs version**

```
> svm install latest
```

**Install specific scriptcs version**

```
> svm install 0.13.3
```

**Set active scriptcs version**

```
> svm use 0.13.3
```

**List installed scriptcs versions**

```
> svm list

 scriptcs version manager - 0.3.8

 The following scriptcs versions are installed:

      my-dev-build    [ C:\Dev\scriptcs\Release\bin ]
   *  0.13.3
      0.13.2
```