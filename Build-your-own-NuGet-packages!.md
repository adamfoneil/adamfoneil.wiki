If you have code that you reuse or want to reuse among your portfolio of applications, using NuGet packages to achieve reuse is a great approach. The main upside is that you can install and manage packages through the built-in package management experience in Visual Studio or your IDE of choice, and not have to copy and paste source assets. I also really like the feeling of a *clean slate*, the ability to focus on a single well-defined problem without the context and distractions of a larger application. The main trade-offs are:

- a degraded debugging experience for package-based code. This is partly mitigated by relatively recent improvements in Visual Studio (for example). But I still run into situations occasionally where I need to remove a package and link the original project to my solution in order to debug something. 
- some housekeeping is involved in managing package hosting, which I'll describe in detail here. The package build experience is very easy in recent Visual Studio/msbuild iterations. The remaining overhead has to do with uploading and managing packages at a hosting location. We'll get to that!

All that said, packaged code overall has been a force multiplier for my productivity, so don't let the trade-offs above deter you. I'll walk through a project of mine [UserVoice.RCL](https://github.com/adamfoneil/UserVoice.RCL) to show how I manage its package capability end-to-end. Note, I'm using Visual Studio entirely for my walkthrough.

---

# Package Development

First, you can build a NuGet package from (I believe) any modern .NET project by going to Project Properties and clicking on the Package tab. You give it a few important settings like the Package Id and Title. You can also set the License and other metadata of interest when you're sharing packages for public use on NuGet.org.

![img](https://adamosoftware.blob.core.windows.net/images/WUKA7XT7Q3.png)

One important consideration: you cannot have **project dependencies** in a project you intend to share as a package. The NuGet standard does a good job of tracking other package dependenices, but it does not handle "References" unless they are part of a normal .NET environment, as far as I know. (And a "normal .NET environment" is not a single, monolithic thing of course.)

![img](https://adamosoftware.blob.core.windows.net/images/R4P5IRLI3A.png)

In the cases where I need something like a project reference or dependency, I use *linked source* from the referenced project. For example, in this very project, I have entity classes in the `Database` project that I need to use in the `RCL` project. I have to link the indivudal .cs files from the source project:

![img](https://adamosoftware.blob.core.windows.net/images/CAW48YLYJ4.png)

Here's the RCL [.csproj](https://github.com/adamfoneil/UserVoice.RCL/blob/master/UserVoice.RCL/UserVoice.RCL.csproj). Note the `Compile Include` items below:

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PackageId>AO.UserVoice.RCL</PackageId>
    <Title>User Engagement Portal</Title>
    <GeneratePackageOnBuild>True</GeneratePackageOnBuild>
    <Description>Test cases, UAT features, issue reporting and feature voting for Blazor Server apps</Description>
    <Copyright>Copyright (c) 2022 Adam O'Neil</Copyright>
    <PackageProjectUrl>https://github.com/adamfoneil/UserVoice.RCL</PackageProjectUrl>
    <Authors>Adam O'Neil</Authors>
    <Version>1.1.2</Version>
    <PackageLicenseExpression>MIT</PackageLicenseExpression>
    <IncludeSymbols>True</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
  </PropertyGroup>

  <ItemGroup>
    <None Remove="Service\Resources\DbSchema.sql" />
  </ItemGroup>

  <ItemGroup>
    <Compile Include="..\UserVoice.Database\AcceptanceRequest.cs" Link="Database\AcceptanceRequest.cs" />
    <Compile Include="..\UserVoice.Database\Comment.cs" Link="Database\Comment.cs" />
    <Compile Include="..\UserVoice.Database\Conventions\BaseEntity.cs" Link="Database\Conventions\BaseEntity.cs" />
    <Compile Include="..\UserVoice.Database\ExternalItem.cs" Link="Database\ExternalItem.cs" />
    <Compile Include="..\UserVoice.Database\Item.cs" Link="Database\Item.cs" />
    <Compile Include="..\UserVoice.Database\ReleaseNoteMarker.cs" Link="Database\ReleaseNoteMarker.cs" />
    <Compile Include="..\UserVoice.Database\UnreadComment.cs" Link="Database\UnreadComment.cs" />
    <Compile Include="..\UserVoice.Database\User.cs" Link="Database\User.cs" />
    <Compile Include="..\UserVoice.Database\Vote.cs" Link="Database\Vote.cs" />
  </ItemGroup>

  <ItemGroup>
    <EmbeddedResource Include="Service\Resources\DbSchema.sql" />
  </ItemGroup>


  <ItemGroup>
    <SupportedPlatform Include="browser" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="AO.CopyObject" Version="1.0.1" />
    <PackageReference Include="AO.Dapper.Repository.SqlServer" Version="1.4.0" />
    <PackageReference Include="AO.GitHubApi" Version="1.0.2" />
    <PackageReference Include="AO.Models" Version="1.1.48" />
    <PackageReference Include="Dapper.QX" Version="1.1.1" />
    <PackageReference Include="Markdig" Version="0.30.4" />
    <PackageReference Include="Microsoft.AspNetCore.Components.Web" Version="6.0.10" />
    <PackageReference Include="Radzen.Blazor" Version="4.4.8" />
  </ItemGroup>

  <ItemGroup>
    <Folder Include="Database\Conventions\" />
  </ItemGroup>

</Project>
```

A few things to note about the .csproj before moving on:
- Note these tags above. This is what gives your package a somewhat better debug experience.
```xml
    <IncludeSymbols>True</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
```
Setting these tags will give you two build outputs:

![img](https://adamosoftware.blob.core.windows.net/images/7HAOQ65SFF.png)

Whenever you release updated versions of your package, you must include both files. Visual Studio will automatically download symbols while debugging via the [Source Link](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/sourcelink) feature. Note that I've had mixed results debugging packaged code. Part of the issue is that there seems to be a very finicky mechanism at heart that Visual Studio uses to verify that some source goes with some set of debug symbols. For example, I use [AppVeyor](https://ci.appveyor.com/) as a continuous deployment provider for some of my stuff. Pictured below is the build output from my project [Dapper.QX](https://github.com/adamfoneil/Dapper.QX). I have run into difficulties debugging code locally that was built with AppVeyor for reasons I can't quite figure out. It has to do with the related symbol package (.snupkg) not being updated at NuGet.org, or something. When I build packages on AppVeyor, I see the two build outputs (.nupkg and .snupkg) and need to make sure they both get pushed to NuGet.org whenever I push an update.

![img](https://adamosoftware.blob.core.windows.net/images/2OE4S2IF3L.png)

# Hosting Packages
Creating packages is fun, but not useful until you host them somewhere so that the general public or just your team can install them. The general public hosting destination is [NuGet.org](https://www.nuget.org/). I use this myself for a number of things, but for a team working on closed-source projects, you wouldn't want to use this. In fact, I've lately been using an Azure blob storage account for several of my packages (uncluding the UserVoice.RCL one here) because I realized that so much of what I do is too opinionated and unique for general purpose use. But how do you get started?

I recommend a tool called [sleet](https://github.com/emgarten/Sleet), built by a member of Microsoft's NuGet team. You install it as a global .NET CLI tool. Sleet supports a variety of hosting destinations. I think if you're not into cloud-based destinations like Azure or Amazon, you'll be interested in the [local hosting option](https://github.com/emgarten/Sleet/blob/main/doc/feed-type-local.md). I'm not familiar with that. The way I use sleet is to have a small config file (sleet.json) in the root of my main `repos` folder where all my local development happens.

![img](https://adamosoftware.blob.core.windows.net/images/C9OJL2YYPR.png)

It has some sensitive details that I've blurred out, but this is the file structure.

![img](https://adamosoftware.blob.core.windows.net/images/72SIBKPFGZ.png)

Now, whenever I want to push an updated package version, I navigate to the build folder, delete any prior versions that I know have been pushed in the past, and type the command **sleet push .**.

![img](https://adamosoftware.blob.core.windows.net/images/QWXQJM6V6R.png)

It's important to delete any prior versions that have been pushed already or sleet will give an error.

# Consuming/Using Packages
Once you're building and hosting packages, the last step is to start consuming them in other projects where they're needed. If you're hosting them on NuGet.org, then this is pretty seamless in Visual Studio as NuGet.org is already setup by default in Visual Studio. But you'll need to add your own sources in the Visual Studio package sources dialog:

![img](https://adamosoftware.blob.core.windows.net/images/GGR0ZB5EKG.png)

My experience is all with public/unsecured hosting locations. I have to bear that in mind when building packages used with closed-source projects. For reusable code that works with proprietary/closed-source things, I take care to write methods that accept open database connections (`IDbConnection` or `SqlConnection`) rather than opening connections themselves, for example. I take care not to include sensitive configuration within the packages themselves. I've blurred out one of the package sources. Although technically it's public and anyone with the URL there would be able to use it as a package source, the methods within the installed .dlls would fail unless the caller already had access to the backend assets this code works with. It would be possible to setup a secure hosting location. This is what Telerik does, for example, to secure their licensed products. But I've never set up this king of thing before.

In addition to adding custom package sources in your Visual Studio setup, the one other useful thing to do is to enable your projects themselves to restore packages from custom sources. This comes into play with continuous integration solutions where the build machine is different from the dev machine. The one thing I do is add the `RestoreAdditionalProjectSources` tag:

![img](https://adamosoftware.blob.core.windows.net/images/XKIAFDZA20.png)

This screenshot is taken from a closed-source project that use several of my open-source packages. (The "AO." naming convention reflects my recognition that these things, while useful in my own environment, are too opinionated and unique for wider adoption. But they are out there for anyone to check out.) This [blog](https://www.meziantou.net/defining-nuget-sources-in-the-csproj.htm) was helpful to me when figuring this out.

Once you've done this, you can install and manage packages in your projects in the usual way -- either with the Visual Studio Manage Packages dialog or the command line.

![img](https://adamosoftware.blob.core.windows.net/images/C6MR06DZE5.png)