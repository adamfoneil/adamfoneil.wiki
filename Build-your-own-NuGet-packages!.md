If you have code that you reuse or want to reuse among your portfolio of applications, using NuGet packages as a way to enable code reuse is a great way to approach. The main upside is that you can install and manage packages through the built-in package management experience in Visual Studio or your IDE of choice, and not have to copy and paste source assets. The main trade-offs are:

- a degraded debugging experience for package-based code. This is partly mitigated by relatively recent improvements in Visual Studio (for example). But I still run into situations occasionally where I need to remove a package and link the original project to my solution in order to debug something. 
- some housekeeping is involved in managing package hosting, which I'll describe in detail here. The package build experience is very easy in recent Visual Studio/msbuild iterations. The remaining overhead has to do with uploading and managing packages at a hosting location. We'll get to that!

Still, packaged code overall has been a force multiplier for my productivity, so don't let the trade-offs above deter you. I'll walk through a project of mine [UserVoice.RCL](https://github.com/adamfoneil/UserVoice.RCL) to show how I manage its package capability end-to-end. Note, I'm using Visual Studio entirely for my walkthrough.

---

First, you can build a NuGet package from (I believe) any modern .NET project by going to Project Properties and clicking on the Package tab. You give it a few important settings like the Package Id and Title. You can also set the License and other metadata of interest when you're sharing packages for public use on NuGet.org.

![img](https://adamosoftware.blob.core.windows.net/images/WUKA7XT7Q3.png)

One important consideration: you cannot have **project dependencies** in a project you intend to share as a package. The NuGet standard does a good job of tracking other package dependenices, but it does not handle "References" unless they are part of a normal .NET environment, as far as I know. (And a "normal .NET environment" is not a single, monolithic thing of course.)

![img](https://adamosoftware.blob.core.windows.net/images/R4P5IRLI3A.png)

In the cases where I need something like a project reference or dependency, I use *linked source* from the referenced project. For example, in this very project, I have entity classes in the `Database` project that I need to use in the `RCL` project. I have to link the indivudal .cs files from the source project:

![img](https://adamosoftware.blob.core.windows.net/images/CAW48YLYJ4.png)