`IEXSharp` pre-releases are on GitHub Packages. This is to prevent confusion on NuGet, so that all packages on NuGet are full releases.

To use GitHub Packages with Visual Studio, first, click the gear icon to open the NuGet Package Sources.

![nuget settings](https://user-images.githubusercontent.com/366757/106564001-7fd4be00-64e1-11eb-8a44-dc0c8e6cec8a.png)

Then, click the green + to add another source. You can name it as you wish, but for the source, put https://nuget.pkg.github.com/vslee/index.json. Then click `Update` and then `OK`.

![](https://user-images.githubusercontent.com/366757/106563645-f2916980-64e0-11eb-8828-092ef8177524.png)

For some reason, GitHub does not allow unauthenticated access to the package repository. (There is a [discussion](https://github.community/t/download-from-github-package-registry-without-authentication/14407) asking them to change this.) In the meantime, I have created a token for anyone to use in order to access the `IEXSharp` packages:

User name: vslee

Password: f2761da6e654f058ed543b00d015fcfdcdfe32c6

![nuget auth login](https://user-images.githubusercontent.com/366757/106564613-4fd9ea80-64e2-11eb-8a40-361e8c066d65.png)


After entering these, you will be able to see and install the pre-release packages. Make sure you use `VSLee.IEXSharp` and not the plain `IEXSharp`. The plain `IEXSharp` was accidentally created by an [ancient commit](https://github.com/vslee/IEXSharp/commit/7c7d8da12838ac6d732ae4b6d5e832fac92ea42c), which has since [been reverted](https://github.com/vslee/IEXSharp/commit/17d3d30d1851776b98be6c4cec1b112d00aa4692).
If you don't see any packages listed, make sure you check the "Include prerelease" box.

![viewing pre-releases](https://user-images.githubusercontent.com/366757/106564627-54060800-64e2-11eb-97d4-01a80f6db7b0.png)
