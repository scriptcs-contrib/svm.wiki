The `svm list` command allows you to list all the installed scriptcs versions or return the active scriptcs version.

## List installed versions

The following command will list the active installed version.

```Shell
  svm list
```

**Example**

This example displays the installed versions on a machine. The asterisk (*) indicates the active version.

```Shell
 > svm list

 scriptcs version manager - 0.3.3

  The following scriptcs versions are installed:

      0.10.2
      0.11.0
   *  0.12.0
```

## List active version

The following command will list all the installed versions.

```Shell
  svm list [-a|-active]
```

**Example**

This example displays the installed versions on a machine. The asterisk (*) indicates the active version.

```Shell
 > svm list -a

 scriptcs version manager - 0.3.3

  The following is the active scriptcs version:

   0.12.0
```
