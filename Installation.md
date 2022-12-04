# Setup and Installation

## System Requirements
- Windows 10 or 11
- DirectX 11.3 compatible graphics card (we recommend a GTX970 or later)

# Installation
- Download and install [.net 5.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-5.0.404-windows-x64-installer)
- On Windows 10 you also need [Windows Graphics tools](https://docs.microsoft.com/en-us/windows/uwp/gaming/use-the-directx-runtime-and-visual-studio-graphics-diagnostic-features):
  - Open Window _Settings_ > _Apps_> _Apps & features/Optional features_.
  - If _Graphics Tools_ is already listed under Installed features, then you're done. Otherwise, click Add a feature.
  - Search for and/or select _Graphics Tools_, and then click Install.
- Download and unzip the [latest release](https://github.com/still-scene/t3/releases)
- Start `StartT3.exe`


# Installing with development environment

For developing and debugging c# Operators we recommend setting up the development environment and running it from an IDE like Visual Studio:

Please follow the steps in [Readme](https://github.com/still-scene/t3/blob/master/README.md/).

## Setting the startup directory in Visual Studio:
![image](https://user-images.githubusercontent.com/1732545/174494539-39e09a80-89df-4ffd-8c5d-67f93fc249a1.png)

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