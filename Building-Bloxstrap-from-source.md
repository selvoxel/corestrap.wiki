These are instructions for people who want to compile and build the source code for contributing, debugging, etc. If you simply just want to download and install Bloxstrap, see the [Installing section in the README](https://github.com/pizzaboxer/bloxstrap/blob/main/README.md#Installing).

Note that this can only be done on Windows as this uses the .NET Desktop Runtime.

First, download the source repository using your method of choice (git clone, GitHub Desktop, as a [zip archive](https://github.com/pizzaboxer/bloxstrap/archive/refs/heads/main.zip), etc). 

From there, there's two ways to build the source code. If you don't already have Visual Studio installed, it's recommended to just [build with .NET CLI](#build-with-net-cli).

Note that these instructions are for building a release binary. Otherwise, you can just use Visual Studio's debugging tools.

## Build with Visual Studio

Open `Bloxstrap.sln` in Visual Studio, right-click the Bloxstrap project in the Solution Explorer, and select 'Publish'. Configure your build options if you need to (you shouldn't have to change anything), and click 'Publish'. 

You can choose between compiling for x64 and x86 by changing the selected .pubxml config.

![image](https://user-images.githubusercontent.com/41478239/224970252-469512a9-d8fa-4bf4-ab68-1bb445d0608b.png)
![image](https://user-images.githubusercontent.com/41478239/224979003-24fbc3fc-6bc1-4da5-a8c1-273371260f67.png)

## Build with .NET CLI
If you don't have Visual Studio installed, you can just download and install the [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download) for this one.

Open a terminal, and set your location to the folder containing `Bloxstrap.sln`. Then, run the following command:
```
> dotnet publish /p:PublishProfile=Publish-x64
```
To build for x86, change `Publish-x64` to `Publish-x86`.

If you need to configure any build options, run `dotnet help publish` to learn how to configure options for publishing.

## After you've finished building
Navigate to the Bloxstrap folder (the one containing Bloxstrap.csproj), where the compiled binaries are located in `bin\Release\net6.0-windows\publish`. From there, you can either run and install it fresh, or copy it into your Bloxstrap install location.

![image](https://user-images.githubusercontent.com/41478239/224980158-466c7fe0-555f-4e16-a776-78a175a3938c.png)

If you've come this far, you may also want to disable automatic updating for convenience.