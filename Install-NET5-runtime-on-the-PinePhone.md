It's really easy:
```
$ curl https://dotnet.microsoft.com/download/dotnet-core/scripts/v1/dotnet-install.sh > dotnet-install.sh
$ chmod +x dotnet-install.sh
$ sudo ./dotnet-install.sh --runtime dotnet --channel 5.0 --install-dir /usr/bin
$ dotnet --info

Host (useful for support):
  Version: 5.0.2
  Commit:  cb5f173b96

.NET SDKs installed:
  No SDKs were found.

.NET runtimes installed:
  Microsoft.NETCore.App 5.0.1 [/usr/bin/shared/Microsoft.NETCore.App]
  Microsoft.NETCore.App 5.0.2 [/usr/bin/shared/Microsoft.NETCore.App]

To install additional .NET runtimes or SDKs:
  https://aka.ms/dotnet-download
```