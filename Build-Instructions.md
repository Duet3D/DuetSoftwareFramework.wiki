In order to build packages like those on the package feed, check out the `build.sh` script in the `pkg` directory.
If you wish to make changes to the existing software and to test it, you need to get the [latest .NET SDK](https://dotnet.microsoft.com/download/dotnet-core) first.

# Building on a remote system

Every .NET application of DSF is references the `DotnetPublishSsh` package which allows you to compile and upload .NET applications for ARMv7/AArch64.
In order to use this, it is recommended to enable remote `root` access first.
To do so, open `/etc/ssh/sshd_config` with an editor of your choice, look for the line

```
#PermitRootLogin prohibit-password
```

and replace it with

```
PermitRootLogin yes
```

Once done, restart the SSH daemon and change the root password to e.g. `raspberry`:

```
sudo systemctl restart sshd
sudo passwd
```

Then make sure to shut down all the DSF components before you continue, else you may get errors:

```
sudo systemctl stop duetcontrolserver
sudo systemctl stop duetwebserver
```

After that, open a new local console in one of the DSF application directories (where a .csproj file lies) and run:

```
dotnet publish-ssh -r linux-arm --ssh-host duet3 --ssh-user root --ssh-password raspberry --ssh-path /opt/dsf/bin /p:DefineConstants=VERIFY_OBJECT_MODEL
```

This will replace the stock DSF component with your own compiled variant.
If you do not wish to publish everything to your board at the time of compiling, have a look at the `dotnet publish` command.

Note that the last `VERIFY_OBJECT_MODEL` parameter is used to report when missing keys from RRF are supposed to be merged into the main DSF object model.

# Building on the SBC itself

Of course you can compile the required components on the SBC itself. Once the latest .NET SDK has been installed, enter the directory of the DSF application you want to compile and run `dotnet build`. This will generate suitable binaries for you.
