# Setup and Installation / Tooll3
⚠ This page is covering an earlier version of Tooll/TiXL. 
For installing the latest version follow [this guide](help.Installation).

# Installation 
Click the download button for your operating system:

Linux is not officially supported (yet), but some users have [had success with it](https://github.com/tixl3d/tixl/wiki/help.InstallLinux)

## System Requirements

- Windows 10 or 11
- DirectX 11.3 compatible graphics card (we recommend a GTX970 or later)

# Installation

- Download and install:
  - [.NET 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) and make sure you pick the [x64 installer](https://builds.dotnet.microsoft.com/dotnet/Sdk/6.0.428/dotnet-sdk-6.0.428-win-x64.exe) of the latest version.
    - Here is a direct link: https://builds.dotnet.microsoft.com/dotnet/Sdk/6.0.428/dotnet-sdk-6.0.428-win-x64.exe
  - [Microsoft Visual C++ redistributable](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170)
- You will also need the [Windows Graphics tools](https://docs.microsoft.com/en-us/windows/uwp/gaming/use-the-directx-runtime-and-visual-studio-graphics-diagnostic-features):
  - Open Window _Settings_ > _System_ > _Optional features_.
  - If _Graphics Tools_ is already listed under Installed features, then you're done.
  - Otherwise, click _Add an optional feature_.
  - Search and select _Graphics Tools_, and click Install.
- Download and unzip the [latest release](https://github.com/tixl3d/tixl/releases):
  - **DO NOT UNZIP INTO PROGRAM FILES**, Tooll3 needs to be able to write in its directory.
  - Avoid OneDrive. 

- Start `StartT3.exe`

- If you are using a laptop, make sure that TiXL is running on the dedicated GPU (Nvidia or AMD), otherwise you may see slow performance or crashes. 
  - In Windows 11 this is in Settings -> System -> Display -> Graphics. 
  - Go to "Add an app" -> "Browse" navigate to your TiXL installation folder and select "T3Editor.exe". 
  - In the "Options" for the entry select "High performance". 
  - In earlier versions of Windows you can set it in the driver utility for your GPU.

# Installing with development environment

For developing and debugging C# Operators we recommend setting up the development
environment and running it from an IDE like Visual Studio:

### Dependencies

If you don't have a .NET IDE installed already, download and install [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/downloads/) 
   
- In the installer, make sure to select the features:
  - .NET Desktop Application development
  - .NET 4.7.1  (on the right side)
- Download and install [.NET 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- You might also want to download and install a git client, like [git-fork](https://git-fork.com/). Alternatively, you can install the bare bone git scm.
- You also need to install [Windows Graphics tools](#Installation)

### Cloning the repository

#### If you don't have a GitHub account

Ideally, it would be better to sign-up. It's free and only takes a minute or so. This allows you to share your changes with the community. If not, do the following:

- Make sure that you have git scm installed ([see above](#Dependencies))
- In file explorer, right-click on the folder where you want to install T3 and select _Open git bash here_
- Clone the repository:

```
git clone git@github.com:tixl3d/tixl.git
```

#### If you have a GitHub account

- We recommend using ssh
- Make sure you have an ssh-key installed correctly. GitHub has [excellent documentation](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) on this topic
- With Fork you just clone the repository
- If you're using the command-line:

```
git clone  git@github.com:tixl3d/tixl.git
```

#### Github desktop

If you use a Github account, but are uncomfortable with terminals, Github provides a pretty good [desktop application](https://desktop.github.com/) for that matter.

### Resolve build dependencies

Initialize dependencies and the default view layouts. If you cleaned your solution with Visual Studio, you might need to run the `install.bat` script gain. 

Go to the Install folder and run install.bat 
it will prompt you with a question, file or folder, choose folder. 

## Building and starting

1. Open `t3.sln`
2. In the Solution Explorer right click on Player and select Publish
3. Click on the Publish button
4. Build the solution
3. Start the project in `Debug` or `Release` mode


## Here is a Video showing the entire Visual Studio Install and Build process.

https://github.com/tixl3d/tixl/assets/3755089/670fe461-e5bc-4974-a59c-40c2946814cd

## Setting the startup directory in Rider:

![image](https://user-images.githubusercontent.com/1732545/174494554-190fc962-c2ee-419d-b607-3702a77a6fc7.png)
![image](https://user-images.githubusercontent.com/1732545/174494573-e8d10034-bbdc-4d17-af09-c9e901ede688.png)

# Pitfalls

## Bass.DLL not found...

![image](https://user-images.githubusercontent.com/1732545/174491157-66b7b86b-6672-4bd8-b60e-764cd77dca8e.png)

Solution: Make sure you ran `Install.bat`, [as described here](#Resolve-build-dependencies).

## Can't create fonts texture

![image](https://user-images.githubusercontent.com/1732545/174491197-b217aa4b-6a1a-4955-a71f-18a6aeaf2c47.png)

Solution: Make sure to properly adjust the working directory.
