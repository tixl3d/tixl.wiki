# Setup and Installation

## System Requirements
- Windows 10 or 11
- DirectX 11.3 compatible graphics card (we recommend a GTX970 or later)

# Installation
- Download and install...
  - [.net 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.403-windows-x64-installer)
  - [Microsoft Visual C++ redistributable](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170)
- On Windows 10 you also need [Windows Graphics tools](https://docs.microsoft.com/en-us/windows/uwp/gaming/use-the-directx-runtime-and-visual-studio-graphics-diagnostic-features):
  - Open Window _Settings_ > _Apps_> _Apps & features/Optional features_.
  - If _Graphics Tools_ is already listed under Installed features, then you're done. Otherwise, click Add a feature.
  - Search for and/or select _Graphics Tools_, and then click Install.
- Download and unzip the [latest release](https://github.com/still-scene/t3/releases)
- Start `StartT3.exe`


# Installing with development environment

For developing and debugging c# Operators we recommend setting up the development environment and running it from an IDE like Visual Studio:


### Dependencies

1. We only test on Win10. But Win11 might work too.
2. If you don't have a .net IDE installed already, download and install [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/downloads/) 
   
In the installer, make sure to select the features...
   1. .net Desktop Application development
   2. .net 4.7.1  (on the right side)
4. Download and install [.net 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.403-windows-x64-installer)
3. You might also want to download and install a git client, like https://git-fork.com/ . Alternatively, you can install the bare bone git scm.
4. You also need to install [Windows Graphics tools](https://docs.microsoft.com/en-us/windows/uwp/gaming/use-the-directx-runtime-and-visual-studio-graphics-diagnostic-features)

### Cloning the repository

#### If you don't have a GitHub account 
Ideally, it would be better to sign-up. It's free and only takes a minute or so. This allows you to share your changes with the community. If not, do the following:

1. Make sure that you have git scm installed (see above)
2. Right file explorer right click on the folder you want T3 to install in and select **Open git bash here**
3. Clone:
```git clone git@github.com:still-scene/t3.git```
Note: As of 2021-11-05 we no longer use submodules, so you don't have to care about setting up those.


#### If you have a GitHub account

   1. If you have a GitHub account, we recommend using ssh. Make sure you have an ssh-key installed correctly. GitHub has [excellent documentation](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) on that topic.
      
   2. With Fork you just clone the repository.
   
   3. If you're using the command line

      ```git clone 
      git clone  git@github.com:still-scene/t3.git
      ```

### Completing the installation

   1. Initialize dependencies and the default view layouts. If you cleaned your solution with Visual Studio, you might need to run the install.bat script again. This script should be run from its parent folder like so:

```ps
cd .\Install
.\install.bat
```

## Building and starting

   1. Open `t3.sln`
   2. In the Solution Explorer, right click on **T3** to open the Properties panel. Under the section **Debug**, change the **Working  directory** for all build modes to `..`. This is important, because the Resources folder needs to be on the same logical level as the starting directory. If this is not match, you will experience errors like "t3.ico" not found.
   3. Start the project in Debug or Release mode







## Setting the startup directory in Visual Studio:
![image](https://user-images.githubusercontent.com/1732545/174494539-39e09a80-89df-4ffd-8c5d-67f93fc249a1.png)

## Here is a Video showing the entire Visual Studio Install and Build process.. once you have sucessfully created a Tooll3 repo from Github ..


https://github.com/still-scene/t3/assets/1504019/2163e280-9754-4857-9b73-283517a79dee



## Setting the startup directory in Rider:
![image](https://user-images.githubusercontent.com/1732545/174494554-190fc962-c2ee-419d-b607-3702a77a6fc7.png)
![image](https://user-images.githubusercontent.com/1732545/174494573-e8d10034-bbdc-4d17-af09-c9e901ede688.png)



# Pitfalls

## Bass.DLL not found...
![image](https://user-images.githubusercontent.com/1732545/174491157-66b7b86b-6672-4bd8-b60e-764cd77dca8e.png)

Solution: Make sure to run `Install/install.bat`.

## Can't create fonts texture
![image](https://user-images.githubusercontent.com/1732545/174491197-b217aa4b-6a1a-4955-a71f-18a6aeaf2c47.png)


Solution: Make sure to properly adjust the working directory.

## 